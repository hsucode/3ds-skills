# Application (Object)

*** Represents the current CNext application and its frame window.***  

 The application is the root object for all the other objects you can use
 and access from scripts. It directly aggregates:
 
 The document collection represented by the  object. This collection contains all the documents currently opened by the
 application
 The window collection represented by the 
 object. This collection contains all the windows currently opened by the
 application, each window displaying one of the documents contained in
 the document collection
 The 
 object, providing information about the system environment.

 The active document and the active window are two key objects for the
 application you can access using the 
 and 
 properties respectively. The active window is the window the end user is
 currently working in, and the active document is the document displayed
 in this active window and that the end user is being editing.
 This document sets its workshop, that is the available menus and
 toolbars that make it possible to edit it, according to its type.
 
 When you create or use macros for in-process access, the application
 is always referred to as CATIA.
---

 ## Property Index
 
    [**ActiveDocument**](#ActiveDocument)
  Returns the active document.
 
    [**ActivePrinter**](#ActivePrinter)
  Returns or sets the active printer.
 
    [**ActiveWindow**](#ActiveWindow)
  Returns the active window.
 
    [**CacheSize**](#CacheSize)
  Returns or sets the default local cache size used by the application.
 
    [**Caption**](#Caption)
  Returns or sets the application's window title.
 
    [**DisplayFileAlerts**](#DisplayFileAlerts)
  Returns or sets the application ability to display file alerts.
 
    [**Documents**](#Documents)
  Returns the collection of documents currently managed by the application.
 
    [**FileSearchOrder**](#FileSearchOrder)
  Returns or sets the default path concatenation.
 
    [**FileSystem**](#FileSystem)
  Returns the file system.
 
    [**FullName**](#FullName)
  Returns the application's executable file full name, including its path.
 
    [**HSOSynchronized**](#HSOSynchronized)
  For selection performance purposes, returns or sets the HSO synchronization in comparison with the CSO.
 
    [**Height**](#Height)
  Returns or sets the height of the application's frame window.
 
    [**Interactive**](#Interactive)
  Returns or sets the application sensitivity to end user interactions.
 
    [**Left**](#Left)
  Returns or sets the distance from the application's frame window
 left side to the left side of the screen.
 
    [**LocalCache**](#LocalCache)
  Returns or sets the default local cache path used by the application.
 
    [**Path**](#Path)
  Returns the path of the application's executable files.
 
    [**Printers**](#Printers)
  Returns the collection of the printers currently managed by the application.
 
    [**RefreshDisplay**](#RefreshDisplay)
  Enables or disables the update of the display during the script replay.
 
    [**StatusBar**](#StatusBar)
  Returns or sets the text displayed in the application's window
 status bar.
 
    [**SystemConfiguration**](#SystemConfiguration)
  Returns the system configuration object (an object which
 provides access to system or configuration dependent resources).
 
    [**SystemService**](#SystemService)
  Returns system services.
 
    [**Top**](#Top)
  Returns or sets the distance from the application'si frame window
 top to the top of the screen.
 
    [**UndoRedoLock**](#UndoRedoLock)
  Returns or sets the application status about Undo/Redo.
 
    [**Visible**](#Visible)
  Returns or sets the application's window visibility.
 
    [**Width**](#Width)
  Returns or sets the width of the application's frame window.
 
    [**Windows**](#Windows)
  Returns the collection of windows currently managed by the application.

 ## Method Index
 
    [**CreateSendTo**](#CreateSendTo)
 	 Creates a Send TO.
 
    [**DisableNewUndoRedoTransaction**](#DisableNewUndoRedoTransaction)
  Prevents new Undo/Redo transaction creation.
 
    [**EnableNewUndoRedoTransaction**](#EnableNewUndoRedoTransaction)
  Allows new Undo/Redo transaction creation.
 
    [**FileSelectionBox**](#FileSelectionBox)
  Displays a modal dialog box which can be used to select / enter
 the name of a file to open / save.
 
    [**GetWorkbenchId**](#GetWorkbenchId)
  Returns the identifier of the CATIA current workbench.
 
    [**Help**](#Help)
  Displays application's online help.
 
    [**Quit**](#Quit)
  Exits the application and closes all open documents.
 
    [**StartCommand**](#StartCommand)
  Starts a CATIA command.
 
    [**StartWorkbench**](#StartWorkbench)
  Starts a CATIA workbench.

 ## Properties   

 **Example:**
 
 This example retrieves in ActiveDoc the active
 document of the CATIA application.


 **Example:**
 
 This example retrieves in ActivePrinter the active
 printer of the CATIA application.


 **Example:**
 
 This example retrieves in ActiveWin the active
 window of the CATIA application.


 **Example:**
 
 This example sets the cache size for by the CATIA
 application to those defined in LocalCacheSize.


 **Example:**
 
 This example retrieves in Title the CATIA
 application's window title.

 
 The returned value is like this:


 **True** if the application enables file alert display.

 True is the default. A file alert is, for example, the dialog box
 that prompts you that the file you want to save is in read only mode,
 or that the file you want to close needs to be saved.
 It could be handy to disable these file alerts for automation since they
 may freeze your macro execution, waiting for an end user input in the 
 displayed dialog box.

 **Example:**
 
 This example disables file alerts for the CATIA application.


 **Example:**
 
 This example retrieves in DocCollection the collection of
 documents currently managed by the CATIA application.


 **Example:**
 
 This example sets the paths to search for by the CATIA
 application to those defined in PathConcatenation.

 
 Theese methods require the installation of CATIA - PPR xPDM Gateway 1 Product (PX1)
 In case this product is not granted, the first invocation to one of the methods will fail.

 **Example:**
 
 This example retrieves in AppliFileSys the file
 sytem of the CATIA application.


 **Example:**
 
 This example retrieves in ApplicationFullName the
 CATIA application's executable file full name.

 
 The returned value is like this:


 **True**: In this case, Selection methods work directly with CATIA's CSO, to reflect instantly the changes made in Automation Selection.
 This ensures correct selection results, but may impact performance in certain cases.  

 This is the default value at the beginning of a CATIA session.
 
 **False**: In this case, Selection methods work with an internal SO buffer, which allows faster execution
 when performing a large number of CSO-independent Selection calls, or when performing a single Selection call working on a large number of objects (usually the Search method). This may also prevent the features from blinking between two user interactions.
 
 **Note**: even if this property is set to False, the HSO is synchronized in comparison with the CSO at the begining of the following methods:
 
 - Selection.SelectElement2
 - Selection.SelectElement3 
 - Selection.SelectElement4 
 - Selection.IndicateOrSelectElement2D
 - Selection.IndicateOrSelectElement3D
 - Application.StartCommand

 **Example:**
 
 This example sets the height of the CATIA
 application's frame window to 300 pixels.


 **True** if the application is end user interaction sensitive.

 **Example:**
 
 This example makes the CATIA application sensitive
 to end user interactions.


 **Example:**
 
 This example sets the distance from the CATIA
 application's frame window left side to the left side of the screen
 to 150 pixels.


 **Example:**
 
 This example sets the cache path for by the CATIA
 application to those defined in LocalCachePath.


 **Example:**
 
 This example retrieves in ApplicationPath the path where the
 CATIA application executable files are located.

 
 The returned value is like this:


 **Example:**
 
 This example retrieves in PrintersCollection the collection of the
 printers currently managed by the CATIA application.


 **True** (value set by default) if the application's display is refreshed after each method call 
 executed in late binding mode .
 This property does not affect early binding calls nor the get methods because they are never followed 
 by a refresh of the display.

 **Example:**
 
 This example makes the update of the CATIA application's display disabled during the script replay.


 **Example:**
 
 This example retrieves in Text the text displayed in the
 CATIA application's window status bar.

 
 The returned value is like this:


   **Parameters:**

     oConfiguration
    The system configuration object.

 **Example:**
 
 This example retrieves in AppliSysSer the CATIA
 application's system services.


 **Example:**
 
 This example sets the distance from the CATIA 
 application's frame window top to the top of the screen to 50 pixels.


 **True** if the Undo/Redo mechanism is locked.

 False is the default. Since Undo/Redo mechanism uses lots of memory,
 it can be useful to disable it during consuming operations.
 Then Undo and Redo stacks are flushed and no model modification
 is kept until the Undo/Redo mechanism is unlocked.
 It is mandatory to unlock it before the end of the macro.

   Example:  


 **True** if the application's window is visible to the end user.

 **Example:**
 
 This example makes the CATIA application's window visible.


 **Example:**
 
 This example sets the width of the CATIA
 application's frame window to 350 pixels.


 **Example:**
 
 This example retrieves in WinCollection the collection of
 windows currently managed by the CATIA application.


 ## Methods   

 **Note**: preventing Undo/Redo transaction creation must not be done when a selection is required
 in the macro

 Do not forget to call 
 at the end of the macro or before selection to restore the common behavior.

 **Example:**
 
 This example prevents new transactions to be created, which may increase performance.


 **Example:**
 
 This example restores the common behavior after 
 has been called. ""


   **Parameters:**

     iTitle
    The title of the dialog box.
 
     iExtension
    A file extension filter.
 
     iMode
    The mode in which to run the dialog box (either CatFileSelectionModeOpen or
 CatFileSelectionModeSave.
 
     oFilePath
    The return string containing the full path of the selected file, or a zero-length
 string if the user selects Cancel.

 **Example:**
 
 This example asks the user to select a text file and prints the path of the selected
 file.


   **Parameters:**

     oworkbenchId
    The id of the current workbench.

   **Parameters:**

     iHelpID
      Identifier of the help message to display

 **Example:**
 
 This example displays the string referred to by the HelpKey
 message key in the message catalog concatenation. 


 **Example:**
 
 This example exits the CATIA application
 and closes all its open documents.


   **Parameters:**

     iCommandId
    The id of the command to be started. This id can be the name of the 
 command or its alias.

   **Parameters:**

     iworkbenchId
    The id of the workbench to be started.

---
