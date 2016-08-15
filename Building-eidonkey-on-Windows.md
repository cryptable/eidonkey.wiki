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

openssl 1.0.2h (optionally)
---------------------------

Compiling of needed packages
============================
