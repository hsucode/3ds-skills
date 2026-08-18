# DNBFastenerNewMfgPosServices (Object)

*** ***  

---

 ## Method Index
 
    [**GetFlaggedFasteners**](#GetFlaggedFasteners)
  Gets List of flagged DELMIAFasteners.
 
    [**GetNumberOfFlaggedFasteners**](#GetNumberOfFlaggedFasteners)
  Gets number of flagged DELMIAFasteners.
 
    [**SetFlag**](#SetFlag)
  flags a specified DELMIAFastener to create a new manufacturing fastener in its place.
 
    [**SetFlagOnFasteners**](#SetFlagOnFasteners)
  flags a list of DELMIAFasteners to create  new manufacturing fasteners in their place.
 
    [**UnsetFlag**](#UnsetFlag)
  unflags a flagged DELMIAFastener to create a new manufacturing fastener in its place.
 
    [**UnsetFlagOnFasteners**](#UnsetFlagOnFasteners)
  unflags a list of DELMIAFasteners to create  new manufacturing fasteners in their place.

 ## Methods   

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerNewMfgPosServices")
 myObject.GetFlaggedFasteners ArrayFastener	

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerNewMfgPosServices")
 NbFastener = myObject.GetNumberOfFlaggedFasteners 	

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerNewMfgPosServices")
 myObject.SetFlag MyFastener
 always returns S_OK even the function is not successful. For example the fastener is already flagged.

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerNewMfgPosServices")
 myObject.SetFlagOnFasteners ArrayFastener
 always returns S_OK even the function is not successful. For example the fasteners are already flagged.

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerNewMfgPosServices")
 myObject.UnsetFlag MyFastener
 always returns S_OK even the function is not successful. For example the fastener is not flagged.

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerNewMfgPosServices")
 myObject.UnsetFlagOnFasteners ArrayFastener
 always returns S_OK even the function is not successful. For example the fasteners are not flagged.

---
