Boost.Build Python port is a implementation in Python, which is:

* Easier to work on
* Faster
* Has better error reporting

We use Python 2 at present.

## Getting Started

On Linux, build as follows:

    cd src/engine
    ./build.sh --with-python=/usr

On Windows, build as follows:

    cd src/engine
    .\build.bat
    rmdir /S /Q bin.ntx86
    "c:\Program Files (x86)\Microsoft Visual Studio 14.0"\VC\vcvarsall.bat
    .\bootstrap\jam0 -f build.jam --toolset=vc14 "--toolset-root=C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\Tools\..\..\VC\ " --with-python="C:\Python27"
    
Then:

1. Go to the example/hello

1. Create file user-config.jam, with "using gcc ;" as the content.

1. Run `b2 --python --user-config=user-config.jam`