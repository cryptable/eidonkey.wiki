Thanks to Windows where I lose complete control from the Pincode Application, I needed to perform some interprocess communication. For this I chose nanomsg, because it seemed to be well intergrated into Rust and all platforms.

Installation of needed package
==============================
This explains the 64-bit compilation of eidonkey for Windows. For a 32bit version you need probably change the 64 to 32b but do use the provided documentation of the packages.

Visual Studio 2015 Community for C++
------------------------------------
You need a C++ compiler for Rust to compile to the binaries and other packages, like openssl, wxwidgets and nanomsg.

Rust compiler for Visual Studio 2015
------------------------------------
You need to install the Rust language, because the eidonkey is written in Rust. It will use the Visual Studio 2015 C++ compiler to compile it down to a binary for Windows.
Probably the MingW compiler will also function, but this is not tested (Yet).
When you need to compile on command line on Windows, you need to execute vcvarsall.bat <arch> to set the necessary environment variables
´´´
"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" amd64
´´´
reference: [explanation vcvarsall.bat](https://msdn.microsoft.com/en-us/library/f2ccy3wt.aspx)

CMake 3.x
---------
To build the pincode dialog executable, which is written in C++ and wxWidgets, you need CMake 3.X (latest is OK). Though it supports CMake 3.x and up.
Don't forget to add the CMake 'bin' directory to your PATH environment, so it can be used from command line.

Git
---
You will need git to download the packages.

wxWidgets 3.1 (optionally)
--------------------------
You can install wxWidgets from a Windows installer, which is probably the most practical and will be detected by cmake if you set the path in the CMakeLists.txt.
```
if(WIN32)
	set(wxWidgets_ROOT_DIR C:/wxwidgets-3.1.0)
endif()
```
CMake is also needed to build the nanomsg package for IPC between the pincode dialog and the service.

openssl 1.0.2h (optionally)
---------------------------
You can also install the openssl from the binaries. OpenSSL will be needed for Rust-openssl.

ActivePerl (optionally)
-----------------------
When you want to build openssl you need activePerl to execute the configuration script. (It will be time openssl starts using cmake ;-))

Compiling of needed packages
============================
When you compile all packages yourself (except cmake, rust, activeperl and Visual Studio), it is advisable (certainly on Windows) to choose a path to install the include file, libraries and binaries.
We call this path the <common> directory. As common directory you could use:
```
C:\Users\<your username>\workspace\common
```
I have a workspace directory where I work from and perform the git clone commands. It is only important that the sources of the patched rust-openssl and eidonkey are on the same level. Eidonkey replaces the official rust-openssl with the patched one to support CAs.

openssl
-------
You can also build openssl yourself on Windows, but you have to install ActivePerl first to execute the build script. Download the source and execute following command in the openssl directory:
```
"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" amd64
perl Configure VC-WIN64 --prefix=<common>
ms\do_win64a
nmake -f ms\ntdll.mak
cd out32dll
..\ms\test
```
To install, change the lines in ntdll.mak to your common directory:
```
NSTALLTOP=<common>
OPENSSLDIR=<common>
```
Save and run:
```
nmake -f ms\ntdll.mak
```
Now is openssl install in your <common> directory. If you set you PATH to the <common>\bin directory, you can run openssl.exe command. If you also set the OPENSSL_CONF=<common>\openssl.cnf, you can use the PKI functionalities of openssl.
For static libraries you can use the nt.mak file (probably).

rust-openssl
------------
You need to get rust-openssl from the fork of eidonkey. There is a change in it to setup a CA and SSL certificate signed by the CA. You perform a git clone of the rust-openssl in the same directory where you will git clone eidonkey. This is because eidonkey has a fixed link to rust-openssl. This is hopefully temporary ;-).
Rust-openssl uses the OPENSSL_INCLUDE_DIR and OPENSSL_LIB_DIR environment variables to find the include files an library files of openssl.
```
set OPENSSL_INCLUDE_DIR=<common>\include
set OPENSSL_LIB_DIR=<common>\lib
```
Probably you have to rename the libeay32.lib to eay32.lib and libssl32.lib to ssl32.lib so rust-openssl are able to find the libraries. (It is multiplatform and comes from MacOS and Linux development). 
After the configuration, you can build it like:
```
git clone https://github.com/ddt-tdd/rust-openssl.git
git checkout v0.7.14.1
cd rust-openssl\openssl
cargo build
```

nanomsg
-------

Nanomsg was chosen as an IPC which is multiplatform. This provides the communication between the pincode dialog and the service.
nanomsg is build using cmake.
```
git clone https://github.com/nanomsg/nanomsg.git
cd nanomsg-1.0.0
mkdir build
cd build
cmake -G "Visual Studio 14 2015 Win64" .. -DCMAKE_INSTALL_PREFIX=<common>
cmake --build . --config Release --target install
```

pincode
-------

The pincode dialog is a GUI application based on wxWidgets. It is a C++ application, which is completely standalone.

eidonkey
--------

This is the http-service, which talks to the eId card. It uses the pincode application to demand the user for the pincode. The communication between the pincode app is one-way and uses nanomsg framework.
