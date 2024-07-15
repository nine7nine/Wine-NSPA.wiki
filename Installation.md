## Installation

![](https://github.com/nine7nine/Wine-NSPA/blob/main/examples/images/terminal-banner.png)

_____________________

On ArchLinux (or Arch-based Distros):

1. clone this repo via `git clone https://github.com/nine7nine/Wine-NSPA.git`
2. `cd` into the `wine-nspa-8x-git` directory
3. execute `makepkg -si`

...and when rebuilding: `makepkg -fsi`.

___NOTE: I don't provide build instructions for other distributions, as I only use Archlinux and lack the time && resources to test other popular distros... It should be possible, and I would be happy to add instructions: should someone else provide them / test it out! (eg: there is a script for building non-makepkg builds).___
____________________

## Installation with PI Mutex Support 

At this time librtpi will likely need to be built manually. This is easy:

1. Get the code: https://github.com/nine7nine/librtpi
2. `cd` into the `librtpi` directory
3. Build and install it:

#### 64-bit Libs
```
$ ./configure --prefix=usr
$ make
$ sudo make install
```

After building/installing the 64bit libs, but Before building the 32bit libs, execute:

```
$ make clean
```

#### 32bit support:
```
$ ./configure CC="gcc -m32" CXX="g++ -m32" PKG_CONFIG="i686-pc-linux-gnu-pkg-config" --host=i686-pc-linux-gnu --libdir=/usr/lib32 --prefix=/usr/lib32
$ make
$ sudo make install
```

You need both 32bit/64bit versions to build with 32/64bit Wine-NSPA. The above is using the libs paths on Arch, other distros may use other paths, such as `/usr/lib64`, `/usr/lib32` or whatever. But as I use Arch - that's what i focus on. 



Once you have successfully installed librtpi on your system, the next step you will need to do is move the the librpti Wine-NSPA patchwork into the Wine-TKG build system:

1. Copy the patches contained in `librpti-stuff` into the `wine-tkg-userpatches` directory.
2. `cd` back into the `wine-nspa-8x-git` directory
3. Build Wine-NSPA normally (as outlined above via `makepkg -si`).

____________________

### SPECIAL NOTE: 

It is recommended to use my kernel (or another RT kernel, especially if using PI Mutexes). I do not use/test other kernels, especially not poorly configured distro kernels that aren't setup to be deterministic or offer low-latency... and before anyone flames about this:

### Stock Arch kernel (Cyclictest):

```
# /dev/cpu_dma_latency set to 0us
policy: fifo: loadavg: 3.10 1.11 0.40 1/437 3469           

T: 0 ( 2745) P:90 I:200 C: 178254 Min:      1 Act:    2 Avg:    2 Max:     161
T: 1 ( 2746) P:90 I:200 C: 178244 Min:      1 Act:    2 Avg:    2 Max:     212
T: 2 ( 2747) P:90 I:200 C: 178235 Min:      1 Act:    2 Avg:    2 Max:     161
T: 3 ( 2748) P:90 I:200 C: 178222 Min:      1 Act:    2 Avg:    2 Max:     510
T: 4 ( 2749) P:90 I:200 C: 178213 Min:      1 Act:    2 Avg:    2 Max:     350
T: 5 ( 2750) P:90 I:200 C: 178205 Min:      1 Act:    2 Avg:    2 Max:     548
T: 6 ( 2751) P:90 I:200 C: 178199 Min:      1 Act:    2 Avg:    2 Max:     175
T: 7 ( 2752) P:90 I:200 C: 178186 Min:      1 Act:    2 Avg:    2 Max:     619
```

### Linux-NSPA (Cyclictest):

```
# /dev/cpu_dma_latency set to 0us
policy: fifo: loadavg: 4.12 2.36 1.80 1/877 7224          

T: 0 ( 7210) P:90 I:200 C:  38605 Min:      1 Act:    2 Avg:    2 Max:      44
T: 1 ( 7211) P:90 I:200 C:  38583 Min:      1 Act:    1 Avg:    2 Max:      51
T: 2 ( 7212) P:90 I:200 C:  38578 Min:      1 Act:    2 Avg:    2 Max:      55
T: 3 ( 7213) P:90 I:200 C:  38564 Min:      1 Act:    1 Avg:    2 Max:      46
T: 4 ( 7214) P:90 I:200 C:  38550 Min:      1 Act:    2 Avg:    2 Max:      43
T: 5 ( 7215) P:90 I:200 C:  38538 Min:      1 Act:    2 Avg:    2 Max:      63
T: 6 ( 7216) P:90 I:200 C:  38525 Min:      1 Act:    1 Avg:    1 Max:      43
T: 7 ( 7217) P:90 I:200 C:  38513 Min:      1 Act:    1 Avg:    2 Max:      44
```

While not an extensive stresstest - you get the idea, stock kernels are non-deterministic. 

The differences are staggering.

Linux-NSPA can be found here:

https://github.com/nine7nine/Linux-NSPA-pkgbuild
