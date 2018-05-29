# **Essence** - An Operating System

## Discussion

Visit https://essence.handmade.network/forums.

## Building

Download this project's source. 

    git clone https://github.com/nakst/essence.git

Compile and run the build system.

    gcc -o build -g util/build.cpp -Wall -std=c++11
    ./build

Follow the on-screen instructions to build a cross compiler.

**Warning: This software is still in development. Just because I've commited some code doesn't mean I don't think there are bugs in it!**

You can then run the build system again to build the operating system, and test it in an emulator. If you have Qemu installed, try the command `t2`. If you have VirtualBox installed, make a 64MB drive called `vbox.vdi` in the `essence` folder, and try the command `v` for a much smoother experience than in Qemu.

## Documentation

*Warning: This is a work in progress and may be out of date as the API is still evolving.*

[Essence Documentation](https://nakst.github.io/essence_documentation/)