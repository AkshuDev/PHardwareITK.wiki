# Extensions

# Table of Contents
1. What are PHardwareITK Extensions?
2. Types of Extensions.
3. What do they do?
4. How to download them?
5. How to use them.
6. Requirements to use them.
7. Examples.

# What are PHardwareITK Extensions?
PHardwareITK Extensions are Extensions to Pheonix Hardware Interface Toolkit. These Enhance the capabilities of the module itself. They might enhance any aspect of the module or create a new aspect in itself. Inside the PHardwareITK (main module) the Extensions submodule stores the basic extensions that might be used by the main module itself but isn't required hence, the submodule is known as Extensions. There are many default extensions some of them are ->


1. HyperIn: Enhances Python's functions that take input in or might provide separate functions, for example the input function. It adds colors, foreground, background, cache, graphical elements and more.
2. HyperOut: Same as HyperIn but for Output functions.
3. Windows: Provides Windows functions/macros, and also emulates windows functions. Useful for python projects using windows api. **NOTE: This extension doesn't use any windows binary or used reverse-engineering to form the code. All Code is written from scratch and by the use of documentations available online.**
4. C: Emulates C but in Python via Pure Python. It contains a not so developer friendly typedefs, structs, data types, funcs, memory operations and more. For better version use the module extension PHardwareITK_C.
5. C_IO: Basically C Extension but for Input/Output. For example File management via fopen, and more.

# Types of Extensions
There are 2 types of Extensions in the PHardwareITK family.

## Base Extensions
These extensions come pre-coded inside the Extensions Submodule of the PHardwareITK (main module). They are often used by other code of PHardwareITK module. Examples were provided above.

## Separate/Module Extensions
These Extensions are not pre-installed/pre-coded and are often downloaded via package managers such as **pip**. These are not used by the main module itself but these types of extensions do need the presence of the main module. Example PHardwareITK_C (phardwareitk_c on PyPi)..

These modules have a naming scheme. They are often divided into 2 parts **(family name)** and **(extension name)** and are joined via a **_**.

# What do they do?
As told before, they enhance the capabilities of the main module such as adding support for C or Windows or Linux and more. They might also add new capabilities into the module itself.

# How to download them?
You can only download the **Module Extensions** as the **Base Extensions** are pre-coded/pre-installed. To install them you must use a package manager such as **pip** and install them via their name which follow the naming scheme provided above.

**Bash/Powershell/Cmd**
```bash
    pip install <module name>
```

Example -

**Bash/Powershell/Cmd**
```bash
    pip install phardwareitk_c
```

# How to use them
you can use them in 2 different ways depending on the type of module you want to use -
## Base Extensions
To use base module, you can import them from the Extensions submodule inside the PHardwareITK main module -

**Python**
```python
    from phardwareitk import Extensions as ext
    from phardwareitk.Extensions import HyperOut
    
    HyperOut.printH("Hello", "World!", FontEnabled=True, Font=ext.TextFont(font_color=ext.Color("green"))) # Output -> Hello World! (in green color)
```

## Separate/Module Extensions
To use module extensions, you will have to import them as a module -

**Python**
```python
    from phardwareitk_c.stdint import *

    myvalue = int8_t(256)
    myptr = intptr(int8_t, myvalue) # Points to myvalue's virtual memory address

    print(myvalue) # Output -> 256
    print(myptr) # Output -> *int8_t at <some address>
```

# Requirements to use them
Requirements to use these extensions depend on which type you want to use

## Base Extensions
No Requirements

## Separate/Module Extensions
Need to have the main module of the family installed. In this case, you need PHardwareITK (phardwareitk on PyPi) installed on your system.