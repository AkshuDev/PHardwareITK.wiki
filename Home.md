<img src="https://github.com/AkshuDev/PHardwareITK/blob/master/Images/Logo/PHardwareITK-logo.png?raw=true" alt="Logo" width=250 height=250>

# Welcome to the PHardwareITK wiki!
This is not a documentation but will rather teach you how to use it.

# Table of Contents

1. What is PHardwareITK?
2. Basic Stuff
3. Structure of PHardwareITK
4. How It can be used

# What is PHardwareITK?

PHardwareITK is a python module family designed to provide users a toolkit for handling Hardware level tasks or Low Level tasks that are usually done in C or such. The main module is PHardwareITK itself (phardwareitk on PyPi). Extensions for the main module and the main module togather make the PHardwareITK family.

The Extensions of PHardwareITK usually have 2 parts. Part 1 is the family itself hence: PHardwareITK (phardwareitk on PyPi), and Part 2 is the extension name. For example -> Pheonix Hardware Interface Toolkit Extension C is called PHardwareITK_C and phardwareitk_c on PyPi.

It provides a comprehensive toolkit that includes working with files, system, C, Assembly, GUI, Windows, Linux, and more. It also includes a full blown Virtual Machine (**It is more of a computer on its own**) that has custom BIOS, accepts only .vasm (**Virtual Assembly**) and .py (**Python**) files.

# Basic Stuff

To install PHardwareITK

**Bash**
```bash
    pip install phardwareitk
```

**Cmd**
```cmd
    pip install phardwareitk
```

**Powershell**
```powershell
    pip install phardwareitk
```

Always Remember that the actual name of the module is in lowercase.

# Structure of PHardwareITK

PHardwareITK has a very easy to understand Structure


    PHardwareITK -
      System -
        ... (py files)
      FileSystem -
        ... (py files)
      GUI -
        ... (py files)
      CLI -
        ... (py files)
      ErrorSystem -
        ... (py files)
      GPU -
        ... (py files)
      Memory -
        ... (py files)
      HGame -
        ... (py files)
      ModuleController (**kinda useless**) -
        ... (py files)
      PLTEC -
        ... (py files)
      PENV -
        ... (py files)
      Extensions -
        ... (py files)
      Dependencies.py
      LIB.py

# How It can be used

PHardwareITK can be used in various ways the most common way is to communicate to Hardware or emulate Low Level languages. For one example let's take the Extensions/C.py file which is used to emulate C in Python. Python is made by C and also provides CTypes which is a really useful module but rather this file (C.py) actually even supports funcs like sizeof and uses a bunch of classes. It has pointers and more. Here take this code for example -

```python
    from phardwareitk.Extensions import C
    # Making a structure like this
    # struct mystruct {
    #     uint8_t Val1;
    #     uint8_t Val2;
    #     uint64_t ExtraVal;
    #     char* Operation;
    #     char Reserved[6];
    # };
    mystructformat = {
        "Val1": {
            "type": Uint8_t,
            "value": None
        },
        "Val2": {
            "type": Uint8_t,
            "value": None
        },
        "ExtraVal": {
            "type": Uint64_t,
            "value": None
        },
        "Operation": {
            "type": Pointer[Char],
            "value": None
        },
        "Reserved": {
            "type": Array[Char, 6],
            "value": None
        }
    }
    mystruct = Struct(mystructformat)
    with open("test.bin", "rb") as f: #Assuming a test.bin file exists with the data
        mystruct.fill_f(f) # Automatically fills the struct with the needed number of bytes
    print(mystruct.access("Operation")) # Gets the value of Operation
```

This basically Makes a structure but in Python instead of C. Now we do have the structs module in Python but the struct module has limited format, for example it doesn't have pointers unless used in '@' mode. C.py File Gives full C structure functionality.

So PHardwareITK has n number of uses.