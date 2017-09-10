![loader_diagram](https://github.com/enjhnsn2/reilex/blob/master/wiki/loader_diagram.png)  

The loader parses the metadata from the executable file in order extract relevant sections of the file
as well as provide a convenient interface for the end user to access the data if necessary.
  
Currently the loader supports:
* 32 bit ELF
* 64 bit ELF

The name of the header fields follow elf header convention and can be found for example on the [ELF Wiki](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format). 

Example: 

    >>> from loader import *
    >>> my_bin = load_elf("tests/pathing_test")
    >>> print(hex(my_bin.f_head.e_entry))
    0x400490