Web Giraffe is a library of components to build a system for distributing work among a number of workers.  The current system is broken into the following logical processes:

Client - Library for spawning and interacting with the system
Supervisor - Responsible for work sharding and life cycle management of the workers
Worker - Applies user specific algorithms in parallel without locking the user interface

Known to work with the following browsers:
- Chrome 40.0.2214.111 (Official Build) 

Should work with the following:
- Chrome 35+
- Firefox 29+
- Opera 26+

Known not to work with (yet):
- Firefox: Sub worker needs to be finished
- IE (needs a lot of love)

Dependencies:
- WebWorker
- MessageChannel
- Promise (web standard, not Promise/A spec)
