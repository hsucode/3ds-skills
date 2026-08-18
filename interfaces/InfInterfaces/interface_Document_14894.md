# Document (Object)

*** Represents the document.***  

 The document is the object handled by the operating system as a whole
 that stores your data in files and databases.
 It is assigned a type determined by its contents. It may contain other
 documents with a different type. For example,
 a PartDocument contains a part and can be contained in a ProductDocument.
 A workshop is associated with a document to gather all the commands
 that can be used to create, modify, and edit the objects making up the
 the document. These commands are arranged in menus and toolbars.
 
   **See also:** 
   , , 

---

 ## Property Index
 
    [**Cameras**](#Cameras)
  Returns the document's collection of cameras.
 
    [**CurrentFilter**](#CurrentFilter)
  Returns or sets the current visualization filter.
 
    [**CurrentLayer**](#CurrentLayer)
  Returns or sets the current layer.
 
    [**FullName**](#FullName)
  Returns the document's full file name, including its path.
 
    [**Path**](#Path)
  Returns the document's file path.
 
    [**ReadOnly**](#ReadOnly)
  Returns whether the file containing the document can be read only,
 on can be read and written.
 
    [**Saved**](#Saved)
  Returns whether the document has been modified, and thus needs to be
 saved.
 
    [**SeeHiddenElements**](#SeeHiddenElements)
  Returns or sets the document's hidden elements visibility.
 
    [**Selection**](#Selection)
   Returns the current selection.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates the document.
 
    [**Close**](#Close)
  Closes the document.
 
    [**CreateFilter**](#CreateFilter)
  Creates a new visualization filter from a name and a definition.
 
    [**CreateReferenceFromName**](#CreateReferenceFromName)
  Creates a reference from a GenericNaming label.
 
    [**ExportData**](#ExportData)
  Exports the data contained in the document to another format.
 
    [**GetWorkbench**](#GetWorkbench)
  Returns one of the workbenches of the document.
 
    [**Indicate2D**](#Indicate2D)
  Runs an 2D interactive indication command.
 
    [**Indicate3D**](#Indicate3D)
  Runs an 3D interactive indication command.
 
    [**NewWindow**](#NewWindow)
  Duplicates the window which contains the active document.
 
    [**RemoveFilter**](#RemoveFilter)
  Removes an existing visualization filter.
 
    [**Save**](#Save)
  Saves the document.
 
    [**SaveAs**](#SaveAs)
  Saves the document with another name.

 ## Properties   

 **Example:**
 
 This example retrieves in CameraCollection the collection of
 cameras attached to the Doc document.


 **Example:**
 
 This example makes the filter named "Filter001" as the current visualization filter
 for the Doc document.


 **Example:**
 
 This example makes the layer named "Layer 3" as the current layer 
 for the Doc document. 


 **Example:**
 
 This example retrieves in DocFullName the Doc
 document's full file name.

 The returned value is like this:


 **Example:**
 
 This example retrieves in DocPath the path where the
 Doc document is stored.

 The returned value is like this:


 **True** if the file is read-only. 

 **Example:**
 
 This example retrieves in IsReadOnly the ability to read,
 and possibly to write in, the file containing the Doc document.


 **Example:**
 
 This example retrieves in HasChanged whether the Doc
 document needs to be saved.


 **True** if the document's hidden elements are visible to the user.

 **Example:**
 
 This example makes the Doc document's hidden elements visible.


 **Example:**
 
 This example returns in CurSel the current selection
 in the Doc document


 ## Methods   

 **Example:**
 
 This example activates the Doc document.


 **Example:**
 
 This example closes the Doc document


   **Parameters:**

     iFilterName
      The filter name.
 
     iFilterDefinition
   	 The filter definition
 
 **Example:**
 
 This example creates the filter named "Filter001" and with "layer= 2 & layer= 1" definition
 for the Doc document.


   **Parameters:**

     iLabel
      The GenericNaming identification for an object.

   **Returns:** 
    The reference to the object.

   **Parameters:**

     fileName
      The name of the exported file
 
     format
      The name of the format

 **Example:**
 
 This example writes the Doc document in the IGES format
 under the IGESDoc name.


   **Parameters:**

     workbenchName
      The name of the workbench

 **Example:**
 
 This example retrieves the Structural workbench on the Doc
 document


 **Note:**If the scripting language is Visual Basic for Applications or Visual Basic 6 Development Studio, then,
 you have to know that during the execution of an interactive selection method such as this one, no form
 (dialog box) must be displayed, otherwise it would lead to unpredictible results. In a form method, before 
 calling an interactive selection method such as Document.Indicate2D, you must hide all forms, and, after the
 call to the method, you must show the forms.

   **Parameters:**

     iMessage
    A string which instructs the user that he must select a location in the document window.
 This string is displayed in the message area located at the left of the power input area.
 
     oDocumentWindowLocation
    An array made of 2 doubles: X, Y - coordinates array of the location
 the user specified in the document window.
 
     oOutputState
    The state of the indication command once Indicate2D returns. 
 It can be either "Normal" (the indication has succeeded), "Cancel" (the user wants to cancel the VB command, 
 which must exit immediately, see the oOutputState parameter of the 

 method), "Undo" or "Redo". About the use of "Undo" and "Redo", see the example of the
 
 method. 
   Example:  

 ) at the specified location:  ""


 **See also:**
  which can, in particular, enable indication and not selection (positionning the iFilterType parameter to an empty string), whichs enables to subscribe to mouse move 
 events, positionning the iTriggeringOnPreSelection to true.  

 **Note:**If the scripting language is Visual Basic for Applications or Visual Basic 6 Development Studio, then,
 you have to know that during the execution of an interactive selection method such as this one, no form
 (dialog box) must be displayed, otherwise it would lead to unpredictible results. In a form method, before 
 calling an interactive selection method such as Document.Indicate2D, you must hide all forms, and, after the
 call to the method, you must show the forms.

   **Parameters:**

     iPlanarGeometricObject
    A planar geometric object.

 The following objects are supported: 

, 
, 
, 
, 
, 
, 
, 
 and 
. 
     iMessage
    A string which instructs the user that he must select a location in the document window.
 This string is displayed in the message area located at the left of the power input area.
 
     oWindowLocation2D
    An array made of 2 doubles: X, Y - coordinates array of the location
 the user specified in the document window, in the input planar object 
 coordinates system
 
     oWindowLocation3D
    An array made of 3 doubles: X, Y, Z - coordinates array of the location
 the user specified in the document window
 
     oOutputState
    The state of the indication command once Indicate3D returns. 
 It can be either "Normal" (the indication has succeeded), "Cancel" (the user wants to cancel the VB command, 
 which must exit immediately, see the oOutputState parameter of the 
 method), "Undo" or "Redo". About the use of "Undo" and "Redo", see the example of the
 
 method. 
   Example:  

 at the specified location:  ""


 **Example:**
 
 This example creates the MyWindow new window for
 the Doc document.


   **Parameters:**

     iFilterName
      The filter name.
 
 **Example:**
 
 This example removes the filter named "Filter001" for the Doc document.


 **Example:**
 
 This example saves the Doc document.


   **Parameters:**

     fileName
      The name to assign to the document

 **Example:**
 
 This example saves the Doc document with the NewName
 name.


---
