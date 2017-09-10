What is Reilex?

Reilex is a very barebones implementation of a symbolic execution pipeline. Essentially what this means is that it allows for higher level analysis through a well-defined API without making the user do any processing of the binary themselves. It includes:
* Loader
* Machine code -> REIL lifter
* Symbolic Execution Engine
* Some example applications  


To cover the sections of Reilex front to back, read the wiki in the following order:  
Loader->Lifter->Execution Engine->Pathing->Example Applications->Top level API
![reilex_diagram](https://github.com/enjhnsn2/reilex/blob/master/wiki/reilex_diagram.png)