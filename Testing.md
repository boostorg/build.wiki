Boost.Build has an automated test suite in the 'test` subdirectory. Tests are written in Python (requires 2.7).

# Running tests

On Linux, run:

    python test_all.py

On Windows, run:

    C:\Python27\python test_all.py msvc-14.0

you can alter toolchain version to your system, but it has to be explicitly specified.

If you with to test Python port of Boost.Build, add `--python` to the above command lines.

# Creating tests

* To create a completely new test, copy template.py and adjust to taste.
* To add a new test cast to an existing test, just edit it.