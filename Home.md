<img src="https://github.com/AkshuDev/PHardwareITK/blob/master/Images/Logo/PHardwareITK-logo.png?raw=true" alt="Logo" width=250 height=250>

# Welcome to the PHardwareITK wiki!
This is not a documentation but will rather teach you how to use it.

# Table of Contents

1. What is PHardwareITK?
2. Basic Stuff
3. Structure of PHardwareITK
4. How It can be used

# What is PHardwareITK?

PHardwareITK is a python module designed to provide users a toolkit for handling Hardware level tasks or Low Level tasks that are usually done in C or such.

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
    #     uintt64_t ExtraVal;
    #     char* Operation;
    #     char Reserved[6];
    # };
    mystructformat = {
        "Val1": {
            "type": Uint8_t,
            "value": Uint8_t(0)
        },
        "Val2": {
            "type": Uint8_t,
            "value": Uint8_t(0)
        },
        "ExtraVal": {
            "type": Uint64_t,
            "value": Uint64_t(0)
        },
        "Operation": {
            "type": Pointer,
            "value": Pointer(Char())
        },
        "Reserved": {
            "type": Array,
            "value": Array(Char(), 6),
            "length": 6
        }
    }
    mystruct = Struct(mystructformat)
    with open("test.bin", "rb") as f: #Assuming a test.bin file exists with the data
        mystruct.fill_f(f) # Automatically fills the struct with the needed number of bytes
    print(mystruct.access("Operation")) # Gets the value of Operation
```

This basically Makes a structure but in Python instead of C. Now we do have the structs module in Python but the struct module has limited format, for example it doesn't have pointers unless used in '@' mode. C.py File Gives full C structure functionality.

So PHardwareITK has n number of uses.