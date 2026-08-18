# WIText (Object)

*** ***  

---

 ## Property Index
 
    [**FixedText**](#FixedText)
  Returns or sets the value for 'Fixed Text'
 **Role**: Returns or sets the value of 'Fixed Text' to the Activity
 
    [**ResolvedText**](#ResolvedText)
  Returns or sets the value for 'ResolvedText Text'
 **Role**: Returns or sets the value of 'ResolvedText Text' to the Activity
 
    [**UnresolvedText**](#UnresolvedText)
  Returns or sets the value for 'UnresolvedText Text'
 **Role**: Returns or sets the value of 'UnresolvedText Text' to the Activity

 ## Method Index
 
    [**GetAttribute**](#GetAttribute)
  This gets the value of the Attribute.
 
    [**GetGeomAssociatedToAnnotation**](#GetGeomAssociatedToAnnotation)
  Gets the underlying geometry associated to FTA Text Annotation which is
 added as an item to operation of one WIText Activity or added as item to
 a WIText activity.
 
    [**GetHyperLinks**](#GetHyperLinks)
  Retrieves the List of Hyperlinks associated to this activity
 **Role**: Retrieves the List of Hyperlinks associated to this activity

    [**SetAttribute**](#SetAttribute)
  This sets the value of the Attribute

    [**SetHyperLinks**](#SetHyperLinks)
  Sets a List of Hyperlinks to this activity
 **Role**: Sets the List of Hyperlinks to this activity

 ## Properties   

 ## Methods   

   **Parameters:**

     iAttrName
       The Attribute Name whose value we need to get
 
     iAttrValue
       CATUnicodeString value of the Attribute

   **Parameters:**

     iAssignmentType
          Point geometry associated to FTA text.
 
     iAssignmentType
          Type of the Assignment (Item to the Process)

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioPath
          a CATSafeArrayVariant of CATBSTR that has the list of Hyperlinks

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iAttrName
       The Attribute Name whose value we need to get
 
     iAttrValue
       CATUnicodeString value of the Attribute

   **Parameters:**

     iPath
          a CATSafeArrayVariant of CATBSTR that has the list of Hyperlinks.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

---
