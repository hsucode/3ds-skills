# AsmConstraintSettingAtt (Object)

***   Represents the Assembly Constraints setting controller object.***  

 **Role**: the Assembly Constraints setting controller object 
 deals with the setting parameters displayed in the Assembly Constraints
 property page.
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click + left of Mechanical Design to unfold the workbench list   
  - Click Assembly Design: Constraints tab
 ---

 ## Property Index
 
    [**ConstraintCreationMode**](#ConstraintCreationMode)
  Returns or sets the constraint creation setting parameter.
 
    [**PasteComponentMode**](#PasteComponentMode)
  Returns or sets the component paste setting parameter.
 
    [**QuickConstraintMode**](#QuickConstraintMode)
  Returns or sets the quick constraint setting parameter.
 
    [**RedundancyMode**](#RedundancyMode)
  Sets redundancy check option for constraint creation.

 ## Method Index
 
    [**GetConstraintCreationModeInfo**](#GetConstraintCreationModeInfo)
  Retrieves informations about the constraint creation setting parameter.
 
    [**GetPasteComponentModeInfo**](#GetPasteComponentModeInfo)
  Retrieves informations about the component paste setting parameter.
 
    [**GetQuickConstraintModeInfo**](#GetQuickConstraintModeInfo)
  Retrieves informations about the quick constraint setting parameter.
 
    [**GetQuickConstraintOrderedList**](#GetQuickConstraintOrderedList)
  Returns the quick constraint ordered list setting parameter.
 
    [**SetConstraintCreationModeLock**](#SetConstraintCreationModeLock)
  Locks or unlocks the constraint creation setting parameter.
 
    [**SetPasteComponentModeLock**](#SetPasteComponentModeLock)
  Locks or unlocks the component paste setting parameter.
 
    [**SetQuickConstraintModeLock**](#SetQuickConstraintModeLock)
  Locks or unlocks the quick constraint setting parameter.
 
    [**SetQuickConstraintOrderedList**](#SetQuickConstraintOrderedList)
  Sets the quick constraint ordered list setting parameter.

 ## Properties   

 **Example:**
 
 The following example retrieves the constraint creation setting parameter of
 AsmConstraintSettingAtt1 in CreationMode and sets
 the mode to catUsePublishedGeometryAnyLevel.


 **Example:**
 
 The following example retrieves the component paste setting parameter of
 AsmConstraintSettingAtt1 in PasteMode and sets
 the mode to With Cut Only.


 **Example:**
 
 The following example retrieves the quick constraint setting parameter of
 AsmConstraintSettingAtt1 in QuickMode and sets
 the mode to catSpecifiedOrder.


 ## Methods   

   **Parameters:**

     ioList
         The ordered list of constraints type
      The constraints types must be precise strings
 
 **Example:**
 
 The following example retrieves the quick constraint ordered list of
 AsmConstraintSettingAtt1 in QuickList


   **Parameters:**

     iList
         The ordered list of constraints type
      The constraints types must be precise strings
 
 **Example:**
 
 The following example sets the quick constraint ordered list of
 AsmConstraintSettingAtt1


---
