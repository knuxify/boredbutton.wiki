There's a small debugger that is loaded with the program by default. It doesn't do much, except for printing out information about what it's doing.

![bored with debug on](https://awo.oooooooooooooo.ooo/i/6d19.png)

To activate the debugger, run the program with the ``--debug`` switch.

The debug printing functions are handled by the ``debugger.sh`` file. 

There's a value called debug that states if the debug mode is on or off. Possible values are "false" and "true". This value is set to true when the --debug switch is specified: this is handled in the ``arguments.sh`` file.