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
## BasicFileSystem 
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

## JsonFileSystem
1. AppendJsonData: Appends the provided **JSON** formatted data to the desired file.
2. ReadJsonFile: Reads **JSON** Formatted files and returns **dict | list | str**
3. DeleteJsonFile: Similar to **BasicFileSystem.DeleteFile**
4. FileExists: Similar to **BasicFileSystem.FileExists**
5. GetJsonKeys: Returns all keys in a **JSON** Formatted file.
6. GetJsonFileSize: Similar to **BasicFileSystem.GetFileSize**
7. UpdateJsonKey: Updates a **JSON** key in a **JSON** Formatted file.
8. ValidateJson: Validates the desired **JSON** Formatted file.
9. GetJsonFileExtension: Returns the file extension of the desired **JSON** Formatted file.
10. MergeJsonFiles: Merges 2 **JSON** Formatted files into one.
11. CreateJsonBackup: Creates a backup of the desired **JSON** Formatted file.

## LowFileSystem
1. CreateAsmFile: Similar to **BasicFileSystem.CreateFile**
2. ReadAsmFile: Similar to **BasicFileSystem.ReadFile**
3. CompileAsmFile: Compiles the desired Assembly file into a object file.
4. DisassembleAsmFile: Disassembles the desired object file.
5. CreateAsmFromString: Similar to **BasicFileSystem.CreateFile**
6. CreateObjectFile: Compiles a ***C/C++*** file into a object file.
7. LinkObjectFiles: Links multiple object files together into a singular desired executable file.
8. DisassembleObjectFile: Similar to **DisassembleAsmFile**
9. CreateCFile: Similar to **BasicFileSystem.CreateFile**
10. CompileCToObject: Compiles a **C** file into a object file.
11. CreateCppFile: Similar to **BasicFileSystem.CreateFile**
12. CompileCppToObject: Similar to **CompileCFile** but for **C++**
13. CompileCPlusPlus: Compiles a **C++** file into a standalone executable.
14. ReadBinaryFile: Reads the desired binary file.
15. WriteBinaryFile: Writes binary data to the specified Binary file.
16. AppendBinaryFile: Appends binary data to desired Binary file.
17. GetBinaryFileSize: Similar to **BasicFileSystem.GetFileSize**
18. EncryptFile: Encrypts a file using **AES** Encryption.
19. DecryptFile: Decrypts a file using **AES** Decryption.
20. Base64EncodeFile: Encrypts a file using **Base64** Encryption.
21. Base64DecryptFile: Decrypts a file using **Base64** Decryption.

## FileSystem
Contains all the above methods

# Usage
This submodule can be used to work with different types of files.

# Example

```python
    from phardwareitk.FileSystem import FileSystem as fs
    fs.BasicFileSystem.CreateFile("myFile.txt", "Hello World!") # Creates a file 'myFile.txt' with 'Hello World!' written in it
```