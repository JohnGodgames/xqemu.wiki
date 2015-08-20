## Get XQEMU
    git clone https://github.com/espes/xqemu.git

## Compile XQEMU
### For Mac OS X
    ./configure --cc=clang --enable-opengl --disable-vnc --disable-user --target-list=xbox-softmmu --extra-cflags="-march=native" --enable-debug
    make

### For Windows
1. Install MSYS2 x86_64: Follow all the steps on http://msys2.github.io/
2. Open the "MinGW-w64 Win64 Shell" and run:

        pacman -S git python2 make autoconf automake-wrapper mingw-w64-x86_64-libtool mingw-w64-x86_64-gcc mingw-w64-x86_64-pkg-config mingw-w64-x86_64-glib2 mingw-w64-x86_64-glew mingw-w64-x86_64-SDL
        git clone https://github.com/espes/xqemu
        cd xqemu
        git submodule update --init pixman

        ./configure --cc=gcc --python=python2 --enable-opengl --disable-vnc --disable-user --target-list=xbox-softmmu --extra-cflags="-march=native" --enable-debug
        make

**There's a bug with timers on Windows that makes it run much slower than it should. YOU should fix it for me.**

### For Linux
#### Requirements:
* [Everything QEMU requires](http://wiki.qemu.org/Hosts/Linux)
* OpenGL with GLX and GLEW

For **Debian** most build dependencies can be installed by running:

    apt-get build-deps qemu
    apt-get install libglew-dev libtxc-dxtn-s2tc0

#### Building:
    ./configure --python=python2 --enable-opengl --disable-vnc --disable-user --enable-kvm --disable-xen --audio-drv-list=alsa --target-list=xbox-softmmu --extra-cflags="-march=native" --enable-debug 
    make

## Run XQEMU

XQEMU is a Low-Level Emulator, so you need to find a copy of the stuff the Xbox runs when it turns on:

* Xbox MCP-X boot rom
* Xbox 1.0 compatible bios (cromwell, 3944, 4034, 4036, ...)
* Xbox dashboard files on a disk image

Here are some hashes. Check them to avoid common problems:

    MD5 (mcpx_1.0.bin) = d49c52a4102f6df7bcf8d0617ac475ed
    MD5 (3944_1M.bin) = e8b39b98cf775496c1c76e4f7756e6ed
    MD5 (3944_256k.bin) = 542c62cb976a4993c8c5027dff9638ce

If your mcpx dump has an MD5 of 196a5f59a13382c185636e691d6c323d you dumped it badly. It should start with 0x33 0xC0 and end with 0x02 0xEE.

Create an Xbox hard-disk image:
* Create an [xboxhdm](http://sourceforge.net/projects/xboxhdm2/) cd-rom with the dashboard files
* Create a blank hard-disk file: ```qemu-img create -f qcow2 xbox_harddisk.qcow2 8G```
* Run xboxhdm with qemu or something: ```i386-softmmu/qemu-system-i386 -hda xbox_harddisk.qcow2 -cdrom linux.iso```

Launch XQEMU with something like...

    xbox-softmmu/qemu-system-xbox -cpu pentium3 -machine xbox,bootrom=mcpx_rom.bin -m 64 -drive file=xbox_harddisk.qcow2,index=0,media=disk,locked=on -drive index=1,media=cdrom -bios xbox_bios.bin -usb -device usb-xbox-gamepad

On Linux, you can use [KVM](http://www.linux-kvm.org/page/Main_Page) by passing `accel=kvm,kernel_irqchip=off` to -machine. This is not yet recommended.

To run a game from a Xbox DVD image (xiso) you must specify a `file` for the DVD drive:

    xbox-softmmu/qemu-system-xbox -cpu pentium3 -machine xbox,bootrom=mcpx_rom.bin -m 64 -drive file=xbox_harddisk.qcow2,index=0,media=disk,locked=on -drive index=1,media=cdrom,file=path/to/xbox_game.iso -bios xbox_bios.bin -usb -device usb-xbox-gamepad

You can use [extract-xiso](http://sourceforge.net/projects/extract-xiso/) to create xiso images from a folder (which should contain a "default.xbe").

## Debugging Tips
* QEMU can host a gdb stub! Launch with ```-s -S```, and with gdb run `target remote localhost:1234`
    * Protip: You can also attach to it with [IDA](https://www.hex-rays.com/products/ida/) if you're so inclined. You can then load in a database if you export it as a IDC script!
* XQEMU can emulate a XDK serial port (which with a debug bios hosts KD, as in [this](http://msdn.microsoft.com/en-us/library/hh406279.aspx) and [this](http://www.reactos.org/wiki/Techwiki:Kd))! Launch with something like ```-device lpc47m157 -serial unix:/tmp/xserial,server```. With some effort you can wrestle the unix socket into a vm for with WinDbg. There's also a very barebones perl KD client in scripts/windpl
* [apitrace](https://apitrace.github.io/) is useful for tracking down rendering bugs.