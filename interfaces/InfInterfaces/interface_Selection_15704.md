# Selection (Object)

*** Represents the selection.***  

 The Selection object contains the features the end user selected, usually with the mouse, and which are
 candidates as subjects for the next action.
 A feature possess parent objects in the specification tree (hierarchy). For example, the Pad below possess
 parent objects in the specification tree:

 For a given selected feature, its parent objects which are exposed to automation can be accessed through a
 recursive call to the  property. When a given feature is selected, there are three possibilities:
 
 The feature is exposed to automation (a 
 for example, **this is the common case**): the feature can be accessed by all Selection object methods
 The feature is not exposed to automation, but at least one of its parent objects is exposed to automation
 (a DMU Navigator URL for example: the Hyperlink is not exposed to automation, but the root Product, which
 contains the Hyperlink, is exposed to automation):
 
 no access is given to the feature through the 
 and 
 methods of the Selection  object
 nevertheless, the first parent object of the feature, which is exposed to automation (the root Product in our
 example) can be accessed through the 
 and 
 methods The 
, 
, 
, 
, 
, 
 and 
 methods of the Selection object, take into account the feature.  
 For example, if the user:
 
 - Puts a DMU Navigator URL in the clipboard
 - Runs a script calling the PasteSpecial method
 
 then, during the paste, the DMU Navigator URL will be pasted
 
 The feature is not exposed to automation, and he has no parent object which is exposed to automation (a
 ResourcesList object of a .CATProcess for example):
 
 no access is given to the feature through the 
 and 
 methods of the Selection object
 no access is given neither to any parent object of the feature through the 
 and 
 methods
 The 
, 
, 
, 
, 
, 
 and 
 methods of the Selection object take into account the feature.  
 For example, if the user:
 
 - Go to the "DPM - Process and Resource Definition" workshop
 - Puts a ResourcesList object in the clipboard
 - Runs a script calling the Selection.PasteSpecial method
 
 then, during the paste, the ResourcesList object will be pasted.

 **Note**: The 
 object can be accessed through the 
 property . However, when the active window contains the tree described above, the 
 object to use is the one associated to the Product3 
 , which can be accessed through the application of the 
 to this document. You will, for example, determine the 
 object the following way:

 Another 
 object, such as: ""

""(lets take ProductDocument2Selection for example) can only be used if, among the different 
 , there is at least one whose root 
 is ProductDocument2 . Otherwise, results are unpredictable.
---

 ## Property Index
 
    [**Count**](#Count)

    [**Count2**](#Count2)
  Returns the number of SelectedElement objects contained by the current selection.
 
    [**VisProperties**](#VisProperties)
  Manages graphic properties on current selection.

 ## Method Index
 
    [**Add**](#Add)
  Creates a SelectedElement object which Value property is the given automation object, and adds it to the selection.
 
    [**Clear**](#Clear)
  Clears the selection.
 
    [**Copy**](#Copy)
  Copies, in a copy and paste operation.
 
    [**Cut**](#Cut)
  Cuts, in a cut and paste operation.
 
    [**Delete**](#Delete)
  Deletes all selected objects.
 
    [**FilterCorrespondence**](#FilterCorrespondence)
  Specifies if the automation objects appearing as Value property of SelectedElement objects fit a given filter.
 
    [**FindObject**](#FindObject)
  Finds an object in the current selection and deletes it from the selection.
 
    [**IndicateOrSelectElement2D**](#IndicateOrSelectElement2D)
  Runs an interactive command enabling both indication and selection, 2D version.
 
    [**IndicateOrSelectElement3D**](#IndicateOrSelectElement3D)
  Runs an interactive command enabling both indication and selection, 3D version.
 
    [**Item**](#Item)

    [**Item2**](#Item2)
  Returns the iIndex-th SelectedElement object contained by the current selection.
 
    [**Paste**](#Paste)
  Puts the contents of the clipboard in the document at the indicated location.
 
    [**PasteSpecial**](#PasteSpecial)
  Puts the contents of the clipboard in the document at the indicated location, according to the specified format.
 
    [**Remove**](#Remove)

    [**Remove2**](#Remove2)
  Removes the iIndex-th SelectedElement object contained by the current selection.
 
    [**Search**](#Search)
  Finds an object in the document using the Edit/Search grammar.
 
    [**SelectElement2**](#SelectElement2)
  Runs an interactive selection command.
 
    [**SelectElement3**](#SelectElement3)
  Runs an interactive selection command, exhaustive version.
 
    [**SelectElement4**](#SelectElement4)
  Runs an interactive selection command, enabling the selection in a non active document.

 ## Properties   

   **Deprecated:** 
    V5R16 #Count2 . The Count and Item Methods have been replaced by the Count2 and Item2 methods because
 they did not process correctly features which are not exposed to automation (such as a ResourcesList feature of a
 .CATProcess document).

 **Note:** After the execution of the VisProperties methods which update graphic properties of the features,
 selected features which are not exposed to automation will be updated. After the execution of the VisProperties
 methods which consult the selection to give the graphic properties, selected features which are not exposed to
 automation will be consulted.

 **Example:**
 
 This example sets in no show all elements of the current selection:


 ## Methods   

 **Example:**
 
 This example creates a 
 object, which Value property is the ObjectToAdd automation object, the 
 being added to the current selection.   ""


 **Example:**
 
 This example clears the selection. The selection is then empty.


 **Note**: The method (and the script execution) fails if one of the following errors occurs:
 
 - The CSO is empty. The Copy operation could not be performed.
 - No CSO element remains after the filtering through the UI active object. The Copy operation could not be performed.
 
 **Note:** If a selected feature is not exposed to automation, it will be copied into the clipboard all the
 way.

 **Example:**
 
 This example copies, in a copy and paste operation. A selected DMU Navigator URL will be put into the clipboard
 although it is not exposed to automation.


 **Note**: The method (and the script execution) fails if one of the following errors occurs:
 
 - The CSO is empty. The Cut operation could not be performed.
 - No CSO element remains after the filtering through the UI active object. The Cut operation could not be performed.
 
 **Note:** If a selected feature is not exposed to automation, it will be copied into the clipboard and removed
 from the document all the way.

 **Example:**
 
 This example cuts, in a cut and paste opertation. A selected DMU Navigator URL will be put into the clipboard and
 removed from the document, although it is not exposed to automation.


 **Example:**
 
 This example deletes all the selected objects. A selected DMU Navigator URL will be removed from the document,
 although it is not exposed to automation.


   **Parameters:**

     iFilterType
    An array of strings constants to be used as a filter for the kind of element to which current selection object
 must correspond. See the iFilterType parameter of the 

 method. 
     oAllFit
    All current selection objects fit the iFilterType filter, i.e. regarding each of the current selection objects, 
 they all fit one of the iFilterType string constant.
 
   Example:  

 ). If the selected edge has not already been selected, the selected edge is added to the selection, otherwise it is removed from the selection
 - it asks the end user if another edge has to be selected
 
 until the answer of the user to the preceding question is no.  

 Then, it creates an edge fillet (see 
 ) taking into account all the selected edges as fillet specifications.  

 **Note**: The edges which were selected before the script execution are taken into account. Nevertheless,
 if, before the script execution, the selection contained an object which was not a 
 element, the selection is cleared before the first selection proposal.
 **Note**: During the selection of a given edge, the edges already selected remain highlighted. 


 **Example:**
 
 This example searches a Pad object in the
 current selection and puts it into FoundObject.


   **Parameters:**

     iMessage
    A string which instructs the user that he must select a location into the document window or select an object.
 
     iFilterType
    An array of strings constants defining the automation object types with which the selection will be filtered.
 
     iObjectSelectionBeforeCommandUsePossibility
    Enables the script to support the possibility, for the user, to select a required object before running the script.
 See 

 . 
     iTooltip
    Displays a tooltip as soon as an object is located under the mouse without being selected. 
 
     iTriggeringOnMouseMove
    Triggers as soon as a mouse move event is detected. This option beeing set, oOutputState may be valued to
 "MouseMove".
 
     oObjectSelected
     Flag pr�cising if the user choosed the selection or the indication. 
 
     oDocumentWindowLocation
     An array made of 2 doubles: X, Y - coordinates array of the location the user specified in the document window.
 This parameter is valuated only if oObjectSelected equals to false.
 
     oOutputState
    The state of the interactive command once IndicateOrSelectElement2D  returns. The possible values are the same than
 the values described regarding the oOutputState parameter of the 
 method, except that the "MouseMove" value can also be returned.
 
   Example:  

 ), and asks the end user to click to define the circle center.
 When it is done, as the mouse moves without clicking the left button, the script determines the location into
 the drawing window, and the script creates a temporary circle as a feedback.
 A click into the document window or the selection of a point creates definitively the circle 
 (see 
 ) located at the specified location (whether the location is a location into the drawing window or whether it is the existing point location).


   **Parameters:**

     iPlanarGeometricObject
    A planar geometric object.
 
     iMessage
    A string which instructs the user that he must select a location into the document window or select an object.
 
     iFilterType
    An array of strings constants defining the automation object types with which the selection will be filtered.
 
     iObjectSelectionBeforeCommandUsePossibility
    Enables the script to support the possibility, for the user, to select a required object before running the script.
 See 

 .  
     iTooltip
    Displays a tooltip as soon as an object is located under the mouse without being selected. 
 
     iTriggeringOnMouseMove
    Triggers as soon as a mouse move event is detected. This option beeing set, oOutputState may be valued to
 "MouseMove".
 
     oObjectSelected
     Flag pr�cising if the user choosed the selection or the indication. 
 
     oWindowLocation2D
    X, Y - coordinates array of the location the user specified into the document window.
 This parameter is valuated only if oObjectSelected equals to false.
 
     oWindowLocation3D
    X, Y, Z - coordinates array of the location the user specified in the document window.
 This parameter is valuated only if oObjectSelected equals to false.
 
     oOutputState
    The state of the interactive command once IndicateOrSelectElement3D  returns. The possible values are the same than
 the values described regarding the oOutputState parameter of the 
 method, except that the "MouseMove" value can also be returned.
 
   Example:  

 ), asks the end user to select a location into the part window, onto the Plane.1 plane, or to select a point.
 As the mouse moves without clicking the left button, the location into the drawing window is determined, and the
 script creates a temporary point as a feedback.
 A click into the document window or the selection of a point creates definitively the point
 (see 
 ) located at the specified location (whether the location is a location into the part window or whether it is the existing point location).


   **Deprecated:** 
    V5R16 #Item2 . The Count and Item Methods have been replaced by the Count2 and Item2 methods because
 they did not process correctly features which are not exposed to automation (such as a ResourcesList feature of a
 .CATProcess document).

   **Parameters:**

     iIndex
    The index of the 

 object to return, 1&le;iIndex&le;Selection.Count2 . 
     oSelectedElement
    The 
 object 
   Example:  

 method first example.

 **Note**: The method (and the script execution) fails if one of the following errors occurs:
 
 - The CSO is empty. The Paste operation could not be performed.
 - No CSO element remains after the filtering through the UI active object. The Paste operation could not be performed.

 **Example:**
 
 This example pastes, in a cut, or copy, and paste operation. A selected DMU Navigator URL will be put into the
 clipboard and removed from the document, although it is not exposed to automation.


 **Note**: The method (and the script execution) fails if one of the following errors occurs:
 
 - The CSO is empty. The PasteSpecial operation could not be performed.
 - No CSO element remains after the filtering through the UI active object. The PasteSpecial operation could not be performed.

 Formats are: 

 **In all the containers**
 - "CATIA_LINK_FORMAT" to paste "Catia Link Source",
 - "OLE_LINK_FORMAT"   to paste "Ole Link Source",
 - "OLE_EMBED_FORMAT"  to paste "Ole Embed Source".

 **In a Part container**
 - "CATPrtCont"              to paste "As Specified In Part Document",
 - "CATPrtResultWithOutLink" to paste "AsResult",
 - "CATPrtResult"            to paste "AsResultWithLink",
 - "CATMaterialCont"         to paste "As material",
 - "AsMaterialLink"          to paste "As material link",
 - "CATMechProdCont"         to paste "As specified in Assembly",
 - "CATProdCont"             to paste "As specified in Product Structure",
 - "CATIA_SPEC"              to paste "CATIA_SPEC",
 - "CATIA_RESULT"            to paste "CATIA_RESULT".

 **In a Product container**
 - "CATProdCont"      to paste "As specified in Product Structure",
 - "CATSpecBreakLink" to paste "Break Link".

 **In a Process container**
 - "SPPProcessCont" to paste "Simple paste",
 - "SPP_I"          to paste "Paste with Items",
 - "SPP_R"          to paste "Paste with Resources",
 - "SPP_IR"         to paste "Paste with Items and Resources",
 - "SPPI_I"         to paste "Paste with Items and entire hierarchy",
 - "SPPI_R"         to paste "Paste with Resources and entire hierarchy",
 - "SPPI_IR"        to paste "Paste with Items and Resources and entire hierarchy".

 **In a Material container**
 - "CATMaterialCont" to paste "As material",
 - "AsMaterialLink"  to paste "As material link".

 **In a Catalog container**
 - "CATDescriptionFormat" to paste "As defined in catalog instanciation",
 - "CATCtlgChapterFormat" to paste "As defined in catalog document".

 **In a Rendering Scene container**
 - "CATRscLightContainer"       to paste "As light",
 - "CATRscEnvironmentContainer" to paste "As environment",
 - "CATRscShootingContainer"    to paste "As shooting",
 - "CATRscTurntableContainer"   to paste "As turntable".

 **In a Deneb Resource Program container**
 - "DNBProgCont" to paste "Resource Program".

 **In a Behavior container**
 - "Behaviors" to paste "Behaviors".

 **In a CATCamera container**
 - "CATCameraContainer" to paste "Camera".

 To know more about those formats, refer to the interactive command.

 **Example:**
 
 This example pastes, in a cut, or copy, and paste special operation. A selected DMU Navigator URL will be pasted
 from the clipboard at the specified location, although it is not exposed to automation.


   **Deprecated:** 
    V5R16 #Remove2 . This method does the same as the Remove2 method, but it does know how to manage features
 which are not exposed to automation (such as a ResourcesList feature of a .CATProcess document).

   **Parameters:**

     iIndex
    The index of the 

 object to remove, 1&le;iIndex&le;Selection.Count2 . 
 
 **Example:**
 
 This example removes the second 
 object contained by the current selection. ""


 **Note:** After the execution of the Search method, there may be, among the selected features, some which
 are not exposed to automation. 

 **Example:**
 
 The following example searches the objects matching the following criterium in all the document:
 Part.Sketcher.Color='White' . A selected DMU Navigator URL put into the selection although it is not
 exposed to automation.


 **Note**: The 
 object on which the 
 method must be called must be the 
 object obtained the following way: 
 determine the active document, for example, in the following case:

 it will be Product3
 call the 
 property onto this document 
 Otherwise, results are unpredictable.
 **Note:** During the selection scan to find an automation object, a "Product" string constant specified in
 iFilterType will imply that SelectElement2 will also look at the possible automation object specified
 in 
 . After a call to SelectElement2, if the return value equals to "Normal", a call to the 
 
 method will return one, and a call to Item2(1) will return the selected element. **Note: **If the scripting language is Visual Basic for Applications or Visual Basic 6 Development Studio, then,
 you have to know that the use of an interactive selection method such as this one from a form (dialog box) method
 requires some constraints regarding the content of an average form method.  

 If your macro possess a form method which calls the 
 method, then, the content of an average form method of your macro must begin by a test, which checks that no form method is currently being executed and,
 otherwise, go out of the method. This constraint enable to prevent that, during the execution of the
 
 method from a form method, when CATIA asks the end user to select a feature: 
 - the users select a dialog object of a form (CATIA going on asking the end user to select a feature)
 - this selection trigger the corresponding form method
 - this run CATIA automation objects methods, CATIA going on asking the end user to select a feature
 
 which would lead to unpredictable results.  

 The code will be the following way:""


   **Parameters:**

     iFilterType
    An array of strings constants defining the automation object types with which the selection will be filtered.
 During the selection, when the end user will move the mouse (above the geometry or the specification tree), if
 the feature under the mouse does not map iFilterType, the cursor will be the "no entry" cursor.  

 The resulting filter is a logical OR of the supplied strings constants. For instance if the array contains two
 elements "Point" and "Line", when the end user will move the mouse above the geometry, if
 there is a feature under a mouse, which is a 

 object (you have to know that the 
 object is a parent object of the 
 object ), then, the cursor will be a "hand" cursor. At the opposite, if there is a feature under a mouse, which is neither a
 
 nor a 
, the cursor will be a "no entry" cursor. Beside the automation object names, the 
 value names are supported. 
     iMessage
    A string which instructs the user what to select. This string is displayed in the message 
 area located at the left of the power input area.
 
     iObjectSelectionBeforeCommandUsePossibility
    Enables the script to support the possibility, for the user, to select a required object before running the script. 
 If the scripter:
 
 - writes a script calling SelectElement2, giving as iFilterType parameter an array containing one string: "Pad"
 for the first call to SelectElement2 made by the script, the iObjectSelectionBeforeCommandUsePossibility is
 set to True
 the scripter associates the script to an Icon. He will proceed as following:
 
 - in the Tools menu, select the Customize item. A window appears.
 - select the Commands Tab. The window contains two lists.
 - in the list on the left, select the Macros value
 - select the "Show Properties" push button
 - select the button on the right of the Icon label. A window containing a list of icons appears
 - select an Icon
 - select the Close button. The window containing the icon list disappears
 in the list on the right, push the key 1 of the mouse, the cursor beeing on the macro to associate to an Icon.
 Then drag to a desired Toolbar. The Icon has been added to the Toolbar.

 Then the user will be able to implement the following scenario:
 
 - select a Pad
 - select the Icon mentioned above. This runs the script.

 During the execution of the script, the script will detect that the selected Pad is required as input, 
 and the first call to SelectElement2 will not ask to the user to interactively select a Pad: the Pad 
 selected before the script execution will be taken.  

 **Note:**Regarding the features selected by the user (a Pad in the example above), all the automation objects
 specified in 
 for the current selection 
 objects must be used: if an automation object specified in 
 is not asked by the input filter, the SelectElement2 method will ask the user to interactively select an appropriate element.
 A False value for the iObjectSelectionBeforeCommandUsePossibility parameter may be used although the selection
 is not empty before entering the method. This enables that, during the selection, the selected elements remain
 highlighted. 
 **Caution: **After a call to 
 , the iObjectSelectionBeforeCommandUsePossibility parameter being set to False, the elements which were selected before the call to 
 are not any more in the selection (unless the user selected one of them!). Consequently, such a use of the False value for the
 iObjectSelectionBeforeCommandUsePossibility parameter requires the following code:
 
 - save the selection content in save variables
 call the 
 method, the iObjectSelectionBeforeCommandUsePossibility parameter being set to False
 - copy the selected element to a dedicated variable
 merge the selected element with the save variables, and put the result in the selection. This mean:
 
 - if the selected element does not belong to the save variables, add the save variables to the selection
 otherwise, remove the selected element from the save variables, clear the selection and then, add the save
 variables to the selection

     oOutputState
    The state of the selection command once SelectElement2 returns. It can be either "Normal" 
 (the selection has succeeded), "Cancel" (the user wants to cancel the VB command, which must 
 exit immediately), "Undo" or "Redo".  

 **Note:**The "Cancel" value is returned if one of the following cases occured:
 
 - an external command has been selected
 - the ESCAPE key has been selected
 - another window has been selected, the window document beeing another document than the current document
 
 **Caution:**All scripts should exit (after the necessary cleanings) when the "Cancel" value is returned.
 If the script does not exit (beside the cleanings) when the "Cancel" value is returned, but calls another
 interactive method such as 
 , and, during execution, the user select an external command (which triggers the return of the "Cancel" value), then, the execution of the other interactive method will display
 an error message.
 
   Example:  

 ) in the current  window, and creates a Pad (see 
 ). If, before the script execution, a sketch was already selected, it will be taken into account and the end user will ne be asked to select a sketch.  

 Then, it asks the end user to select an edge of the pad, and creates an edge fillet. Then, is asks the end user to
 select a 1-D entity whose geometry is rectilinear (see 
 ), such as an edge of the Pad.  
 Then, it asks the end user to select a pad face perpendicular to the 1-D entity previously selected. Then, it
 creates a hole at the face selected point, the hole direction being the direction of the 1-D selected entity.  

 During the face selection, the 1-D entity previously selected is highlighted.


   **Parameters:**

     iFilterType
    An array of strings constants defining the automation object types with which the selection will be filtered.
 
     iMessage
    A string which instructs the user what to select. This string is displayed in the message 
 area located at the left of the power input area.
 
     iObjectSelectionBeforeCommandUsePossibility
    Enables the script to support the possibility, for the user, to select required object(s) before running the script.
 See 

 . 
     iMultiSelectionMode
    The type of multi-selection which will be offered to the user.
 
     iTooltip
    Displays a tooltip as soon as an object is located under the mouse without being selected.
 
     oOutputState
    The state of the selection command once SelectElement3 returns. It can be either "Normal", "Cancel", "Undo"
 or "Redo". See 
 . 
   Example:  

 ) into the current Part window, drawing a trap, and performs a symmetry with respect to the XZ plane on the selected points 
 (see 
 ). The points can be selected before the script be run. ""

 
   Example:  


   **Parameters:**

     iFilterType
    An array of strings constants defining the automation object types with which the selection will be filtered. 
 
     iActiveDocumentMessage
    A string which instructs the user what to select, which will be displayed into the active document. This string is
 displayed in the message area located at the left of the power input area.
 
     iNonActiveDocumentMessage
    A string which instructs the user what to select, which will be displayed into the non active document.
 
     iTooltip
    Displays a tooltip as soon as an object is located under the mouse without being selected.
 
     oOutputState
    The state of the selection command once SelectElement3 returns. It can be either "Normal", "Cancel", "Undo".

   Example:  

 , in a part. Then it creates a front view in the drawing, projecting the 3D geometry onto the selected 2-D topological entity.


---
