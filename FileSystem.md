# The PHardwareITK FileSystem submodule
This page will teach you about the FileSystem submodule!

# Table of Contents
1. Files and their purpose
2. Different types of classes
3. Methods of different classes
4. Usage
5. Examples

# Files and their purpose
The FileSystem submodule contains 2 files **__init__.py** and **FileSystem.py**.

The **__init__.py** file only enables the FileSystem submodule to comunicate with the rest of the module.

The **FileSystem.py** file is the main file containing many functions and classes to work with files.

# Different types of classes
The **FileSystem.py** contains multiple classes some include -
### BasicFileSystem 
This class is used to deal with basic files such as ***.txt*** or ***.log***. It also enables the user to work with directories/folders.

## JsonFileSystem
This class is used to deal specifically with ***.json*** files or files formatted like ***JSON***. 

## LowFileSystem
This class is special as this class is used to deal specifically with low-level type files like - ***.bin*** or ***.asm***

***NOTE: This is not a standlone class as it utilizes tools such as 'gcc' or 'objdump'***

## FileSystem
This is a mixed class which includes functions from all the other classes.

# Methods of different classes
## BasicFileSystem
1. CreateFile: Creates the specified file with specified data.
2. AppendFile: Appends specified data to the specified file.
3. ReadFile: Reads data from the specified file, returns a **tuple[bool, str | None]**. True if successful false otherwise.
4. DeleteFile: Deletes the specified file.
5. RenameFile: Moves and renames the specified file to the specified location.
6. FileExists: Returns True if the specified file exists else False.
7. GetFileSize: Gets the file size of the specified file.
8. CopyFile: Copies the specified file to the specified location.
9. MoveFile: Works similar to RenameFile.
10. CreateDirectory: Creates the specified directory.