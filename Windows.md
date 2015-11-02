
# Windows RT support

Boost.Build has initial support for Windows RT. When using Visual Studio 2013, you should be able to run:

    b2 toolset=msvc-12.0 windows-api=store
    b2 toolset=msvc-12.0 windows-api=phone

to build code for store and phone respectively. This only changes compilation options; Windows RT does not provide many API that Win32 has, and if you code uses that API, it will fail to compile.

Visual Studio 2015 has bugs in the command-line tools that prevent building for Windows RT. These were reported and acknowledged by Microsoft, but there's no public tracking URL.