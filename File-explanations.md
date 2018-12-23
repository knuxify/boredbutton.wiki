This document serves as an explanation of what each file is responsible for. It is sorted in alphabetical order.
### arguments.sh
Handles the arguments passed to the program, like ``bored setup`` or ``bored --debug`` (read more about the --debug switch [here](https://github.com/knuxfanwin8/boredbutton/wiki/Using-the-debugger))

### bored
Main project file. Contains all the includes, some basic variables, and cool info.

### setupmenu.sh
The file responsible for the ``bored setup`` menu. All the actual commands and functions are in ``functions.sh``.

### checks.sh
Handles all the basic checks like activity list checks, basic read/write tests and minor fixes for missing files.

### debugger.sh
Defines the debugging function. Read more about this [here](https://github.com/knuxfanwin8/boredbutton/wiki/Using-the-debugger).

### functions.sh
Defines ``bored setup`` functions and a few more.

### gen.sh
Generates the random ID and prints the result. Read more about its inner workings [here](https://github.com/knuxfanwin8/boredbutton/wiki/Idea-lists).

### idealist.txt
The default idea list. Copied into the same directory as the ``bored`` utility after installation.

### install
The installer/builder.

### README.md
The readme. Pretty self-explainatory.

### updater.sh
The updater.