## The setting:

I have a multi-process data acquisition and control architecture that uses both TCP and Unix domain sockets for inter process communication. Central to this architecture is a library that supports event loops and non-blocking communication via sockets and serial devices.

## The problem:

On Cygwin, under certain circumstances, servers listening for connections on a Unix domain socket will block calling accept() after select() indicates that the listening socket is ready for read. I am trying to reproduce those circumstances in a minimal example, but have so far been unsuccessful.

I would like to use this page to try to track what features the application has and what features the minimal example has to try to narrow down what is causing the problem.