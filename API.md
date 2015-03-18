
We have an experimental API that allows IDEs to do basic build tasks. It's implemented on the 'server' branch as part of Python version.

Basics
======

In the simplest case, the API operates over pipes. When starting with `b2 --python --server`, instead of performing a build immediately, we wait for commands on stdin and produce output on stdout. There is also websockets bridge, that accepts websocket connections, starts b2, and routes websocket messages to b2.

Both client and server exchange messages. When using pipes, each message is terminated by a newline, and in case of WebSockets, each messages maps directly to WebSocket message. To allow newline termination, messages themselves may not contain newlines, which is compatible with default behaviour of JSON libraries in both Python ahd Javascript.

Messages can be either requests, or responses, or events, and the mandatory 'type' attribute of the message identifies the type. Message typically contains a 'token' attribute, which is opaque identifier unique to a session, and can be used to associate future messages with the current one.

In the text below, messages will be given in pseudo-JSON - pretty-printed format with comments.

Requests and responses
======================

Requests are messages with the 'type' field of 'request'. They must have a field 'request' describing
what request it is.

Build
-----

The build request has the following structure:
```
{
   'type': 'request',   
   'request': 'build',
   'token': 'T1',
   # Specifies which metatargets must be built.
   'metatargets': ['a', 'b'],
   # Build properties. The list of possible properties is given
   # by get/properties request.
   'properties': {
       'variant': 'release',
       'include': ['foo/include', 'bar/include']
   },
   # When true, the build system should ignore its detection 
   # of already-built targets.
   'redo': false,
   # When true, the build system should behave as usual, except
   # not actually run commands.
   'noexec': false,
}
```
No response is expected, the progress of the build is reported via events.

Get
---

The get request is used to obtain data structures that do not change, and has the following structure:
```
{
    'type': 'request',
    'token': 'T2',
    'request': 'get',
    # The path of object to get.
    'path': 'properties'
}
``` 
This request must result in response of the following format:
```
{
    'type': 'response',
    # Matches token in request.
    'token': 'T2',
    # JSON object with the data
    'response: {...}
}
```

The only path that must be supported for get request at present is 'properties', with the following structure of data:
```
[{
    # Name of a property group. UI is expected to use this grouping in display.
    "name":"Cross-compilation",
    "properties":[
        {
            # id of the property
            "name":"target-os",
            # allowed values
            "values":["aix","eabi","linux","windows"]
        },
        {
            "name":"target-board", 
            "values":[],
            # indicates that this property is not presently applicable, and should
            # not be shown in UI yet. 
            "applicable":false
         }
    ]
}]
```

Get Applicability
-----------------

Given a particular set of properties, determine other options are applicable now. The request is:
```
{
    'type': 'request',
    'token': 'T3',
    'request': 'get-applicability',
    'properties': {        
        'target-os': 'eabi',
        'architecture': 'arm'
    }
}
```
and the response is:
```
{
    'type': 'response',
    'token': 'T3',
    'response': {
        # Indicates that the option is now applicable and should be shown in the UI.
        'target-board': true
    }
}
```

Events
======

Events are used to update on progress of long-running operations, such as build. Often, events form a tree, for example there might be event for start of building targets, event for building a particular target as child of that, and event for a command output as child of that. 

The events that are critical for IDE are related to actually executing commands, and these are as follows:
```

{
    "type":"event",
    "event":"build-action-started"
    "token":140314137095992,
    "commands":["\"/usr/bin/g++\" -O0 -fno-inline -Wall -g -fPIC -c -o \"bin/gcc/debug/64.o\" \"64.cpp\""],
    "sources":["./64.cpp"],
    "targets":["bin/gcc/debug/64.o"],
    "action-name":"gcc.compile.c++"
    "properties":{
        "variant":"debug"
    }
}
{
    "type":"event",
    "event":"build-action-output",
    # Token of 'build-action-started' event to which this output belongs
    "parent":140314137095992,
    "stream":0,
    "output":"64.cpp:10:36: error: size of array âtestâ is negative",
    # Build system opinion whether this output is an error.
    "output-kind":"error"
}
{
    "type":"event",
    "event":"build-action-finished"
    "token":140314137095992,
    "exit-status":1
}
```

The 'build-finished' event reports that entire build has completed:
```
{
    "type":"event",
    "event":"build-finished",
    "success":"true"
}
```

The message events provide additional information, and are fairly open-ended. Some examples follow:
``` 
{
    "type":"event",
    "event":"message",
    "token":"e0",
    "message":"Generating targets",
    # Indicates that this message is a name of major phase of build process. UI
    # might use larger font or font weight to display it.
    "kind":"phase"
}
{
    "token":"e1",
    "type":"event",
    "event":"message",
    "message":"Generating metatarget 'app'",
    # Generic informational message, not requiring particular presentation. 
    "kind":"information"
}
{
    "token":"e3",
    "type":"event",
    "event":"message",
    "message":"Checking for 64-bit",
    # Start of configuration check. UI might want to separately show results
    # of configuration checks.
    "kind":"configuration-check"
}
{
    "type":"event",
    "event":"message",
    "token":"e6",
    # Result of configuration check started earlier
    "kind":"configuration-check-result"
    # Token of earlier message.    
    "parent":"e3",
    # The result of configuration check
    "message":"no"
}
```