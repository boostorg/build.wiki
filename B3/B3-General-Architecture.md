# B3 General Architecture

For now we are assuming that *b3* will stay as a single program or shared library.

## B2 Architecture

Before getting into *b3* architecture we need to understand the current architecture and how we should modify it. Here's roughly what we have:

Module               | Implementation Language |
---------------------|-------------------------|
Project Descriptions | Jam (or Python?)        |
Build System         | Jam or Python           |
Target Graph         | C99                     |
Scheduler            | C99                     |
Executor             | C99                     |

* Project Descriptions: This is what the end users write to describe the build targets.
* Build System: This is the implementation of the tools, meta-targets, and generator of the low level (actualized) targets and actions.
* Target Graph: What it says.. The DAG of low level targets and actions.
* Scheduler: Using the DAG schedules actions to execute within the available parallel slots.
* Executor: Asynchronously runs the actions, collecting output and status results.

The above modules generally communicate from top-to-bottom when a build invocation runs.

The native, C99, implementation of *b2* (once upon a time bjam, and before that jam) has the following distinct feature components:

* Hash: A general hash-table key/value store (but only string keys and values). [C99]
* Jam Interpreter: Reads in and runs the Jam language scripts. Like usual interpreters it works in two phases, compile to instruction stream and evaluation of that instruction stream. [C99]
* Objects: Generic "super-class" for objects that are hashed. [C99]
* Strings: String object (is-a Object) that keeps the string and hash of it around. [C99]
* Property Sets: A key data structure that's a set of gristed strings. [Jam+C99]
* Profile: Memory and performance tracking system. Not only does this track the C99 implementation side, but it also tracks performance for Jam side rules. [C99]
* List & LOL: The list and list-of-lists that is the main data structure for Jam. [C99]
* File System: File system content and information caching. [C99]
* Regex: Simplified regex matching. [C99]
* Glob: File like string matching. [C99]
* Exec: Asynchronous execution of external processes and shell scripts. [C99]
* Memory: Memory allocation, deallocation, and tracking. [C99]
* Header Scan: Scanning and caching of scanning text files for inclusion references. [C99+Jam]

## B3 Modules

We can follow roughly the same modules as *b2* but we have the choice of considering different language implementations for them.

Module               | Implementation Language     |
---------------------|-----------------------------|
Project Descriptions | DSL (i,e, Jam), Python, Lua |
Extensions           | C++, Python, Lua, Haskel    |
Build System         | C++, Python, Lua, Haskel    |
Target Graph         | C++                         |
Scheduler            | C++                         |
Executor             | C++                         |
