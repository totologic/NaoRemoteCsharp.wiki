Basically, the system consists of:
- a socket server in Python running on the Nao, allowing to execute instructions as strings and subscribe/dispatch events
- a socket client in C# with an API dedicated to send instructions and manage events

The python server can be executed through the Choregraph .crg file or in pure Python through the main.py file (in this case it is remoted).

For the C# API, you will find examples in the sources.

Good luck !

Last thing: I developed this piece of software with an old version of Nao's API (in 2012).