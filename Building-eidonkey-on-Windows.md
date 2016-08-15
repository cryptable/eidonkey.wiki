Installation of needed package
==============================

Visual Studio 2015 Community for C++
------------------------------------
You need a C++ compiler for Rust to compile to the binaries and other packages, like openssl, wxwidgets and nanomsg.

Rust compiler for Visual Studio 2015
------------------------------------
You need to install the Rust language, because the eidonkey is written in Rust. It will use the Visual Studio 2015 C++ compiler to compile it down to a binary for Windows.
Probably the MingW compiler will also function, but this is not tested (Yet).

CMake 3.x
---------
To build the pincode dialog executable, which is written in C++ and wxWidgets, you need CMake 3.X (latest is OK). Though it supports CMake 3.x and up.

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

openssl
-------
You can also build openssl yourself on Windows, but you have to install ActivePerl first to execute the build script. Download the source and execute following command in the openssl directory:
```
perl Configure VC-WIN64 --prefix=<common>\openssl
```

rust-openssl
------------
You need to get rust-openssl from the fork of eidonkey. There is a change in it to setup a CA and SSL certificate signed by the CA. You perform a git clone of the rust-openssl in the same directory where you will git clone eidonkey. This is because eidonkey has a fixed link to rust-openssl. This is hopefully temporary ;-).
Rust-openssl uses the OPENSSL_INCLUDE_DIR and OPENSSL_LIB_DIR environment variables to find the include files an library files of openssl.
Probably you have to rename the libeay32.lib to eay32.lib and libssl32.lib to ssl32.lib so rust-openssl are able to find the libraries. (It is multiplatform and comes from MacOS and Linux development)
After the configuration, you can build it like:
```
cargo build
```
nanomsg
-------

Nanomsg was chosen as an IPC which is multiplatform. This provides the communication between the pincode dialog and the service.
nanomsg is build using cmake.