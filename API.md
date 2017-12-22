# API

**Warning: This API is still very much in development and will change a lot. Don't expect this page to be correct, or stay correct.**

## Building
To make a program for the operating system, you'll first want to setup a compile script as shown in compile.sh for the test program. You'll need to link with the `libos.a` library (this will eventually become a dynamically linked library). In the source file you are compiling, include the header `api/os.h`.

## Error Handling

### Non-fatal Errors
Some functions return OSError. If the value is greater than or equal to `-1`, then the function succeeded. This value is usually `OS_SUCCESS`. Otherwise, it will be an error code. You can see all the non-fatal error codes in the file `api/os.h`.

### Fatal Errors
Misuse of the API can generate fatal errors. For example, passing a handle to a function that was previously closed with `OSCloseHandle` will generate the `OS_FATAL_ERROR_INVALID_HANDLE` error. Some processor exceptions, such as division by zero, also cause fatal errors. These will be handled by the debugger that is attached to the process (by default this is the `Desktop` process).

## Core

### OSPrint
`void OSPrint(const char *format, ...)`

Format and print a message. Formats according to the rules described in the `OSFormatString` section.

### OSPrintDirect
`void OSPrintDirect(char *string, size_t stringLength)`

Directly print to the console.

### OSCreateProcess
`OSError OSCreateProcess(const char *executablePath, size_t executablePathLength, OSProcessInformation *information, void *argument)`

Create a new process from the executable at the specified path. The argument can be accessed by the process with `OSGetCreationArgument`. `information` will be filled with the `handle` to the process and the process `pid`. This will currently not return an error if the process creation fails.

### OSCreateThread
`OSError OSCreateThread(OSThreadEntryFunction entryFunction, OSThreadInformation *information, void *argument)`

### OSTerminateThread
`OSError OSTerminateThread(OSHandle thread)`

### OSCreateMutex
`OSHandle OSCreateMutex()`

Create a mutex. Use `OSAcquireMutex` and `OSReleaseMutex` to manage the mutex's state.

### OSAcquireMutex
`OSError OSAcquireMutex(OSHandle handle)`

Acquire a mutex created with `OSCreateMutex`. If the mutex has already been acquired, then the thread will block until it can acquire it. If the thread has already acquired this mutex, it will return with an error. Release the mutex with `OSReleaseMutex`.

### OSReleaseMutex
`OSError OSReleaseMutex(OSHandle handle)`

Release a mutex created with `OSCreateMutex`. If a thread is waiting to acquire the mutex, it will be unblocked. If the mutex is not acquired, or was acquired by a different thread, the procedure will return with an error. 

### OSCloseHandle
`OSError OSCloseHandle(OSHandle handle)`

Close a handle to a kernel object, and destroy it if all handles to it have been closed. This procedure currently only works with mutexes; to destroy a mutex, use this procedure.

## Memory

### OSAllocate
`void *OSAllocate(size_t size)`

Allocate a block of memory with the specified size. Returns NULL if the memory could not be allocated. `size` will be rounded up to the nearest page, and the return value will be on a page boundary.

### OSFree
`OSError OSFree(void *address)`

Free a block of memory allocated with `OSAllocate`. Returns with an error if the block could not be found.

### OSCreateSharedMemory
`OSHandle OSCreateSharedMemory(size_t size)`

### OSShareMemory
`OSHandle OSShareMemory(OSHandle sharedMemoryRegion, OSHandle targetProcess, bool readOnly`

### OSMapSharedMemory
`void *OSMapSharedMemory(OSHandle sharedMemoryRegion, uintptr_t offset, size_t)`

## File I/O

### OSReadEntireFile
`void *OSReadEntireFile(const char *path, size_t pathLength, size_t *fileSize)`
Read all of a file into a heap-allocated buffer. `fileSize` will contain the size of the file. If the file cannot be accessed or does not exist, the return value will be `nullptr`. When the buffer is no longer needed, it can be freed using `OSHeapFree`.

### OSOpenFile
`OSError OSOpenFile(char *path, size_t pathLength, uint64_t flags, OSFileInformation *information)`
Opens or creates a file from the virtual filesystem, returning a handle to access the file. The `path` should be a UTF-8 string of length `pathLength`. `information` will contain the `handle` to access the file in further system calls (close with `OSCloseHandle`), the `size` of the file, and a unique `identifier` that can be used to identify the file. `flags` should contain a group of flags `or`ed together. The available flags are `OS_OPEN_FILE_ACCESS_READ` (indicates the handle will be used to read from the file), `OS_OPEN_FILE_ACCESS_WRITE` (indicates the handle will be used to write to the file), `OS_OPEN_FILE_ACCESS_RESIZE` (indicates the handle will be used to resize file), `OS_OPEN_FILE_ACCESS_DELETE` (indicates the handle will be used to delete, move or rename the file), `OS_OPEN_FILE_EXCLUSIVE_READ` (indicates the file should only be read through this handle), `OS_OPEN_FILE_EXCLUSIVE_WRITE` (indicates the file should only be written through this handle), `OS_OPEN_FILE_EXCLUSIVE_RESIZE` (indicates the file should only be resized through this handle), `OS_OPEN_FILE_EXCLUSIVE_DELETE` (indicates the file should only be moved, renamed or deleted through this handle), `OS_OPEN_FILE_TRUNCATE_IF_FOUND` (indicates the file should be resized to 0 bytes if it already exists; you must also pass the `OS_OPEN_FILE_ACCESS_RESIZE` flag to use this option), `OS_OPEN_FILE_FAIL_IF_FOUND` (fail if the file already exists) and `OS_OPEN_FILE_FAIL_IF_NOT_FOUND` (fail if the file does not already exist).

### OSReadFileSync
`OSError OSReadFileSync(OSHandle file, uint64_t offset, size_t size, void *buffer)`
Read from a file synchronously. The procedure will not return until all the data has been copied into the `buffer`. `offset` and `size` specify the offset into the file and the amount of data that should be read respectively. Both are given in bytes. `file` is the file handle, which is found as the `handle` field in the `OSFileInformation` structure returned from `OSOpenFile`. The file must have been opened with the `OS_OPEN_FILE_ACCESS_READ` flag to use this procedure.

## Graphics

### OSCreateSurface
`OSHandle OSCreateSurface(size_t width, size_t height)`

Creates a surface the current process can access through the returned handle. Returns `OS_INVALID_HANDLE` if the surface could not be created. The `width` and `height` may be rounded up to some interval by the graphics driver.

### OSGetLinearBuffer
`OSError OSGetLinearBuffer(OSHandle handle, OSLinearBuffer *linearBuffer)`

Directly access the bitmap behind a surface. The `linearBuffer` will be filled with the `buffer` itself, the `width` and `height` of the buffer, and the `colorFormat` of the buffer. Modified rectangles must be marked with the `OSInvalidateRectangle` function, otherwise subsequent graphics calls will behave incorrectly.

### OSFillRectangle
`OSError OSFillRectangle(OSHandle surface, OSRectangle rectangle, OSColor color)`

Fill a rectangle on a surface with a single color. 

### OSCopySurface
`OSError OSCopySurface(OSHandle destination, OSHandle source, OSPoint destinationPoint)`

Copy all the modified regions of the `source` surface to the `destination`, where the top-left corner of the `source` surface is placed at the `destinationPoint` on the `destination`.

### OSDrawSurface
`OSError OSDrawSurface(OSHandle destination, OSHandle source, OSRectangle destinationRectangle, OSRectangle sourceRectangle, OSRectangle borderRectangle, OSDrawMode drawMode)`

Alpha-blend the contents of the `sourceRectangle` sub-region of the `source` surface into the `destinationRectangle` on the `destination` surface, using the `drawMode` to determine how the content should be scaled. 

## Messages

### OSGetMessage
`OSError OSGetMessage(OSMessage *message)`

Remove the oldest message from your process's message queue and store it in `message`. If there is no message, the function will return an error.

### OSSendMessage
`OSError OSSendMessage(OSHandle process, OSMessage *message)`

Send a `message` to another `process`. The function will fail if the process's message queue is full.

### OSWaitMessage
`OSError OSWaitMessage(uintptr_t timeoutMs)`

Block the thread until a message is sent to your process, or the timeout is reached, unless `timeoutMs` is set to `OS_WAIT_NO_TIMEOUT`.

## Windows

### OSCreateWindow
`OSWindow *OSCreateWindow(size_t width, size_t height)`

Create a new window of a given `width` and `height`.

### OSUpdateWindow
`OSError OSUpdateWindow(OSWindow *window)`

Copy the changed regions of the window's surface to the screen.

### OSCreateControl
`OSControl *OSCreateControl(OSControlType type)`

### OSAddControl
`OSError OSAddControl(OSWindow *window, OSControl *control, int x, int y)`

### OSProcessGUIMessage
`OSError OSProcessGUIMessage(OSMessage *message)`

### OSDisableControl
`void OSDisableControl(OSControl *control, bool disabled)`

## Heap

### OSHeapAllocate
`void *OSHeapAllocate(size_t size)`

Allocate `size` bytes on the process's heap. Currently this function is not thread-safe. Returns NULL if no memory could be allocated, or `size` was `0`. Currently allocates with a 32-byte granularity.

### OSHeapFree
`void OSHeapFree(void *address)`

Free a block of memory from the heap, starting at `address`. If `address` is NULL the function returns immediately.

## Math
Currently the C functions `fabs`, `abs`, `ifloor`, `iceil`, and `sqrt` are available.

## Miscellaneous

### OSCStringLength
`size_t OSCStringLength(char *string)`

Get the length of a C-style string.

### OSCopyMemory
`void OSCopyMemory(void *destination, void *source, size_t bytes)`

Copy a block of memory of size `bytes` from the `source` to the `destination`.

### OSZeroMemory
`void OSZeroMemory(void *destination, size_t bytes)`

Set every byte in a block of memory to `0`.

### OSCompareBytes
`int OSCompareBytes(void *a, void *b, size_t bytes)`

Compares the contents of each byte in two block of memory, returning `0` if they are equal.

### OSSumBytes
`uint8_t OSSumBytes(uint8_t *source, size_t bytes)`

Find the 8-bit sum of each byte in a block of memory.

### OSFormatString
`size_t OSFormatString(char *buffer, size_t bufferLength, const char *format, ...)`

Format a string according to the `format` and store it in the `buffer` of length `bufferLength`. Returns the number of bytes stored in the `buffer`. In the `format`, `%d` indicates a decimal value, `%X` indicates a hexadecimal value, `%x` indicates an address, `%c` indicates a single Unicode character, `%s` indicates a string of a given length (put the length first), `%z` indicates a C-style string, and `%S` indicates a wide character string.