# **Essence** - An Operating System

## Building

Download this project's source. 

    git clone https://github.com/nakst/essence.git

Compile and run the build system.

    gcc -o build util/build.cpp
    ./build

You will be prompted to build a cross compiler. Select a suitable installation directory; it will be automatically added to your `PATH` variable in `~/.bashrc`. Specify it as a full path (i.e. start it with `/`).

Once built, reload `~/.bashrc`.

    source ~/.bashrc

You can then run the build system again to build the operating system, and test it in an emulator. If you have Qemu installed, try the command `t2`.

## Documentation

*Warning: This is a work in progress and may be out of date as the API is still evolving.*

[Essence Documentation](https://nakst.github.io/essence_documentation/)