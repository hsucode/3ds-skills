# FileSystem (Object)

*** Represents the file system object.***  

 **Role**: The file system object allows you to access and manipulate
 folders and files.
 It can check the existence of, get, create, delete, or copy
 folders and files.
 
   **See also:** 
   , 

---

 ## Property Index
 
    [**FileSeparator**](#FileSeparator)
  Returns the file separator string.
 
    [**PathSeparator**](#PathSeparator)
  Returns the path separator string.
 
    [**TemporaryDirectory**](#TemporaryDirectory)
  Returns the temporary system directory.

 ## Method Index
 
    [**ConcatenatePaths**](#ConcatenatePaths)
  Concatenates two path chunks to make a new path.
 
    [**CopyFile**](#CopyFile)
  Copies a file from one location to another.
 
    [**CopyFolder**](#CopyFolder)
  Recursively copies a folder from one location to another.
 
    [**CreateFile**](#CreateFile)
  Creates a file and returns the associated file object.
 
    [**CreateFolder**](#CreateFolder)
  Creates a folder and returns the associated folder object.
 
    [**DeleteFile**](#DeleteFile)
  Deletes a file.
 
    [**DeleteFolder**](#DeleteFolder)
  Deletes a folder.
 
    [**FileExists**](#FileExists)
  Returns whether a given file exists.
 
    [**FolderExists**](#FolderExists)
  Returns whether a given folder exists.
 
    [**GetFile**](#GetFile)
  Returns a file using its full path.
 
    [**GetFolder**](#GetFolder)
  Returns a folder using its full path.

 ## Properties   

   **Parameters:**

     oTmpDirectory
    The file separator string.

   **Parameters:**

     oTmpDirectory
    The path separator string.

   **Parameters:**

     oTmpDirectory
    A folder which corresponds to the temporary system directory.

 ## Methods   

   **Parameters:**

     iPathChunk1
    The first path chunk (for instance "E:\\tmp").
 
     iPathChunk2
    The second path chunk (for instance "local\myfile.txt").
 
     oPath
    The resulting path (for instance "E:\\tmp\\local\\myfile.txt").

   **Parameters:**

     iSourcePath
      The full path of the source file. 
 
     iDestinationPath
      The full destination path where the source file is to be copied.  
 
     iOverwrite
      Boolean value that is **True** if an existing file with the same name 
   can be overwritten; **False** if it is not, and the copy doesn't take place.
 
 **Example:**
 
 This example copies the file C:\Tests\File1 to C:\Tests\File2
 from the file system object FileSys, except if a file
 with the name C:\Tests\File2 already exists.


   **Parameters:**

     iSourcePath
      The full path of the source folder. 
 
     iDestinationPath
      The full destination path where the source folder, its files, and its subfolders 
   are to be copied.
 
 **Example:**
 
 This example copies the folder "C:\Tests\Fold1" to "C:\Tests\Fold2"
 of the file system object FileSys.


   **Parameters:**

     iPath
      The full path where the file is to be created. 
 
     iOverwrite
      Boolean value that is **True** if an existing file with the same name 
   can be overwritten; **False** if it is not, and the creation doesn't take place.

   **Returns:** 
   	 The created file
 
 **Example:**
 
 This example creates the file C:\Tests\File1 and 
 retrieves it in the file object FileObj
 from the file system object FileSys, except if a file
 with the name  C:\Tests\File1 already exists.


   **Parameters:**

     iPath
      The full path where the folder is to be created. 

   **Returns:** 
   	 The created folder object. If the folder
   already exists, the method fails.
 
 **Example:**
 
 This example creates the folder "C:\Tests\Fold1" and 
 retrieves it in FoldObj from the FileSystem FileSys.


   **Parameters:**

     iPath
      The full path of the file to delete. 
 
 **Example:**
 
 This example deletes the file "C:\Tests\File"
 from the file system object FileSys.


   **Parameters:**

     iPath
      The full path of the folder to delete.
 
 **Example:**
 
 This example deletes the folder "C:\Tests\Fold1"
 from the FileSystem FileSys.


   **Parameters:**

     iPath
      The full path of the file. 
 
 **Example:**
 
 This example retrieves in Exists whether
 the file "C:\Tests\File1" exists in the file system object 
 FileSys.


   **Parameters:**

     iPath
      The full path of the folder. 
 
 **Example:**
 
 This example retrieves in Exists whether
 the folder "C:\Tests\Fold1" exists in the file system object 
 FileSys.


   **Parameters:**

     iPath
      The full path of the file to retrieve. 
 
 **Example:**
 
 This example retrieves the file C:\Tests in the FileObj
 from the file system object FileSys.


   **Parameters:**

     iPath
      The full path of the folder to retrieve. 

   **Returns:** 
   	 The retrieved folder. If the folder
   doesn't exist, the method fails.
 
 **Example:**
 
 This example retrieves the C:Tests folder in FoldObj
 from the file system object FileSys.


---
