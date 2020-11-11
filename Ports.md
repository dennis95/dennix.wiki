# Ports
This page contains information about all ports available for Dennix. All patches and the installation script are available at https://github.com/dennis95/dennix-ports.

## bim
**Version:** 2.6.2  
**Release date:** 2020-11-10

A text editor originally written for ToaruOs.

- Relies on `PATH_MAX`.
- This `install-strip` target uses `install -s` which invokes `strip` which is for the build system instead of the host.

## binutils
**Version:** 2.34  
**Release date:** 2020-02-01  
**Dependencies:** libz

A fork of binutils with Dennix support.

- Patched to add a Dennix target.
- Patched to not use `chown`. (not needed anymore)
- Patched to not use `atof`. (not needed anymore)
- Patched to not use `.init_array`/`.fini_array`. This can be removed after 0.6 release.
- Inclusions of `<memory.h>` and `<sys/param.h>`.

## dxcompress
**Version:** 1.0  
**Release date:** 2020-10-31  
**Dependencies:** liblzma, libz

My own compression/decompression utility.
The first implementation that conforms to the POSIX.1-202x draft 1 `compress` specification.
It also provides the `gzip` and `xz` utilities.

## gcc
**Version:** 9.3.0  
**Release date:** 2020-03-12  
**Dependencies:** binutils, libmpc, libstdc++

A fork of GCC with Dennix support.

- Patched to add a Dennix target.
- Patched to provide a `__SIZE_TYPE__` builtin define.
- Patched to allow installing libstdc++ separately.
- Cannot properly detect endianness when cross-compiling a C++ program to Dennix. This is actually a bug in autoconf (fixed upstream).
  Patched to assume that Dennix is always little-endian.
- For backward compatibility patched to find headers in `/usr/include`. This can be removed.
- For backward compatibility patched to work with missing `<limits.h>`. This can be removed.
- Uses `putenv`.
- Provides a `<float.h>` with an incorrect `FLT_ROUNDS` definition. Patched to use the libm header instead.
- When we switch to using `.init_array`/`.fini_array`, gcc will need to be patched for it.

## libarchive
**Version:** 3.4.2  
**Release date:** 2020-02-11  
**Dependencies:** liblzma, libz

A library for cpio and tar archives. Also provides the `cpio` and `tar` utilities.

- Does a configure check to detect the signature of `readdir_r` which produces the wrong result if `readdir_r` does not exist. (patched)
- Assumes that the `S_IFMT` constants match exactly the bits of the cpio format. I patched it to fix it for tar but that broke it for cpio.
  Now Dennix just uses the same constants as all the other systems, so the patch can be removed.
- Includes `<memory.h>`.

## libgmp
**Version:** 6.1.2  
**Release date:** 2016-12-19

## liblzma
**Version:** 5.2.5  
**Release date:** 2020-03-17

XZ utils usually also provides the `xz` utility, but on Dennix this is handled by dxcompress. So this is just the library.

- Needs an OS-specific way to get the amount of available memory.

## libmpc
**Version:** 1.1.0  
**Release date:** 2018-01-11  
**Dependencies:** libmpfr

- The tarball contains files with missing write permission.

## libmpfr
**Version:** 4.0.2  
**Release date:** 2019-01-31  
**Dependencies:** libgmp

- Fails to properly detect cross-compilation unless `--build` is given explicitly.

## libstdc++
**Version:** 9.3.0  
**Release date:** 2020-03-12

The C++ standard library. It is usually provided as part of GCC but we detach it from the GCC source tree.

- Patched to build with a newer C++ standard because otherwise some libc features do not get detected.
- Needs to be explicitly told about some features of unknown operating systems.

## libz
**Version:** 1.2.8.f

This is Sortix libz.

- Has lots of changes for cleanup compared to upstream zlib.
- Unfortunately it has not been updated to the latest upstream for some time.

## make
**Version:** 4.3  
**Release date:** 2020-01-19

GNU make.

- Tries to use `sizeof` on the `d_name` member of `struct dirent`.
- Uses `putenv`.
- Patched to not use `pathconf`. This can be removed.
- Patched gnulib `getdtablesize`. This can probably be removed.
- Uses POSIX advisory locks. (patched)

## nyancat
**Version:** 1.5.2  
**Release date:** 2018-08-18

Nyancat in a terminal!

- Makefile does not use `DESTDIR`. (patched)
- Patched to not rely on `SIGWINCH`. (not needed anymore)
- Patched to not print floating point numbers.