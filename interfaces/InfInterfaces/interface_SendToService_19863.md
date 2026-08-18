# SendToService (Object)

 This interface allows to use 'Send To' functionalities  
 through an API.  

 **Example:**
 Set Send=CATIA.CreateSendTo()

 This interface requires the installation of CATIA - PPR xPDM Gateway 1 Product (PX1)
 or the installation of the CATIA-SmarTeam plugin.
 In case one of these products is not granted, 
 the first invocation to one of CATIASendToService methods will fail.

---

 ## Method Index
 
    [**AddFile**](#AddFile)
  Adds a file to the list of the files 'to be copied'.
 
    [**GetLastSendToMethodError**](#GetLastSendToMethodError)
  Retreives the diagnosis related to the last call to SendToService interface.
 
    [**GetListOfDependantFile**](#GetListOfDependantFile)
  Retreives the complete list of the files recursively pointed by the  
 file given in argument to SetInitialFile method.
 
    [**GetListOfToBeCopiedFiles**](#GetListOfToBeCopiedFiles)
  Retreives the complete list of the files that will be copied.
 
    [**KeepDirectory**](#KeepDirectory)
  Controls the directory tree structure in the target directory.
 
    [**RemoveFile**](#RemoveFile)
  Removes a file from the list of the files that will be copied.
 
    [**Run**](#Run)
  Executes the copy action, according to previously set files and options.
 
    [**SetDirectoryFile**](#SetDirectoryFile)
  Positions the destination directory.
 
    [**SetDirectoryOneFile**](#SetDirectoryOneFile)
  Allows positioning the destination directory for one given file to be copied.
 
    [**SetInitialFile**](#SetInitialFile)
  Sets the initial file to be copied.
 
    [**SetRenameFile**](#SetRenameFile)
  Renames one file to be copied.

 ## Methods   

   **Parameters:**

     iPath
    : The path of the file to be added to the list of the 'to be copied' files.
 **Example:**

 Send.AddFile(iPath)

   **Parameters:**

      oErrorParam
    A parameter string given together with the error code. 
      oErrorCode
    The last executed method error code:   

   **Parameters:**

      oDependant
    : The table of dependant files. **Example:**

 Send.GetListOfDependantFile(oDependant)

   **Parameters:**

      oWillBeCopied
    : The table of the files that will be copied. **Example:**

 Send.GetListOfToBeCopiedFiles(oWillBeCopied)

   **Parameters:**

     iKeep
   	=1: to preserve the relative tree structure of the files.  
 This option will be effective only if there is a common root directory for all files.
 
     iKeep
    =0: to copy the files directly in the destination directory  **Example:**

 Send.KeepDirectory(ikeep)

   **Parameters:**

     iFile
    : The File (With extension) to be removed from the list of the 'to be copied' files. 
 **Example:**

 Send.RemoveFile(iFile)

   **Parameters:**

     iDirectory
    : The destination directory where the files will be copied.  **Example:**

 Send.SetDirectoryFile(iDirectory)

   **Parameters:**

     iFile
    : The name (Name With extension) of the given file. 
     iDirectory
    : The directory where this file will be copied.  **Example:**

 Send.SetDirectoryOneFile(iFile, iDirectory)

   **Parameters:**

     iPath
    : Full path of the file to be copied. ""


   **Parameters:**

      iOldname
    : The old file name (With extension). 
      iNewName
    : The new file name (Without extension). **Example:**

 Send.SetRenameFile(iOldname, iNewName)

---
