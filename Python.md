Boost.Build Python port is a implementation in Python, which is:

* Easier to work on
* Faster
* Has better error reporting

## Getting Started

From Git, build as follows:

    cd src/engine
    ./build.sh --with-python=/usr

Then:

1. Go to the example/hello

1. Create file user-config.jam, with "using gcc ;" as the content.

1. Run `b2 --python --user-config=user-config.jam`