# PlugMapViewSettingAtt (Object)

*** Interface representing xxx.***  

 **Role**: Components that implement
 DNBIAPlugMapViewSettingAtt are ...
 
 Do not use the DNBIAPlugMapViewSettingAtt interface for such and such

 ClassReference, Class#MethodReference, #InternalMethod...
---

 ## Property Index
 
    [**LogicalDataAttrList**](#LogicalDataAttrList)
  Returns or sets the LogicalDataAttrList parameter.
 
    [**TerminationAttrList**](#TerminationAttrList)
  Returns or sets the ConstraintsSimul parameter.

 ## Method Index
 
    [**AddtoLogicalDataAttrList**](#AddtoLogicalDataAttrList)
  Method to add a parameter to the LogicalDataAttrList.
 
    [**AddtoTerminationAttrList**](#AddtoTerminationAttrList)
  Method to add a parameter to the TerminationAttrList.
 
    [**GetLogicalDataAttrListInfo**](#GetLogicalDataAttrListInfo)
   Retrieves environment informations for the LogicalDataAttrList parameter.
 
    [**GetTerminationAttrListInfo**](#GetTerminationAttrListInfo)
   Retrieves environment informations for the TerminationAttrList parameter.
 
    [**RemovefromLogicalDataAttrList**](#RemovefromLogicalDataAttrList)
  Method to Remove a parameter fron the LogicalDataAttrList.
 
    [**RemovefromTerminationAttrList**](#RemovefromTerminationAttrList)
  Method to Remove a parameter fron the TerminationAttrList.
 
    [**SetLogicalDataAttrListLock**](#SetLogicalDataAttrListLock)
  Locks or unlocks the LogicalDataAttrList parameter.
 
    [**SetTerminationAttrListLock**](#SetTerminationAttrListLock)
  Locks or unlocks the TerminationAttrList parameter.

 ## Properties   

 ## Methods   

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

---
