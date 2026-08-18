# KnowledgeSheetSettingAtt (Object)

***   The interface to access a CATIAKnowledgeSheetSettingAtt.***  

 This interface may be used to read or modify in the CATIA\Tools\Option the settings values
 of Knowledge sheet.---

 ## Property Index
 
    [**DesignTablesCopyData**](#DesignTablesCopyData)
  Returns or sets the DesignTablesCopyData parameter.
 
    [**DesignTablesSynchronization**](#DesignTablesSynchronization)
  Returns or sets the DesignTablesSynchronization parameter.
 
    [**ParameterNameSurroundedByTheSymbol**](#ParameterNameSurroundedByTheSymbol)
  Returns or sets the ParameterNameSurroundedByTheSymbol parameter.
 
    [**ParameterTreeViewWithFormula**](#ParameterTreeViewWithFormula)
  Returns or sets the ParameterTreeViewWithFormula parameter.
 
    [**ParameterTreeViewWithValue**](#ParameterTreeViewWithValue)
  Returns or sets the ParameterTreeViewWithValue parameter.
 
    [**RelationsUpdateInPartContextEvaluateDuringUpdate**](#RelationsUpdateInPartContextEvaluateDuringUpdate)
  Returns or sets the RelationsUpdateInPartContextEvaluateDuringUpdate parameter.
 
    [**RelationsUpdateInPartContextSynchronousRelations**](#RelationsUpdateInPartContextSynchronousRelations)
  Returns or sets the RelationsUpdateInPartContextSynchronousRelations parameter.

 ## Method Index
 
    [**GetDesignTablesCopyDataInfo**](#GetDesignTablesCopyDataInfo)
   Retrieves environment informations for the DesignTablesCopyData parameter.
 
    [**GetDesignTablesSynchronizationInfo**](#GetDesignTablesSynchronizationInfo)
   Retrieves environment informations for the DesignTablesSynchronization parameter.
 
    [**GetParameterNameSurroundedByTheSymbolInfo**](#GetParameterNameSurroundedByTheSymbolInfo)
   Retrieves environment informations for the ParameterNameSurroundedByTheSymbol parameter.
 
    [**GetParameterTreeViewWithFormulaInfo**](#GetParameterTreeViewWithFormulaInfo)
   Retrieves environment informations for the ParameterTreeViewWithFormula parameter.
 
    [**GetParameterTreeViewWithValueInfo**](#GetParameterTreeViewWithValueInfo)
   Retrieves environment informations for the ParameterTreeViewWithValue parameter.
 
    [**GetRelationsUpdateInPartContextEvaluateDuringUpdateInfo**](#GetRelationsUpdateInPartContextEvaluateDuringUpdateInfo)
   Retrieves environment informations for the RelationsUpdateInPartContextEvaluateDuringUpdate parameter.
 
    [**GetRelationsUpdateInPartContextSynchronousRelationsInfo**](#GetRelationsUpdateInPartContextSynchronousRelationsInfo)
   Retrieves environment informations for the RelationsUpdateInPartContextSynchronousRelations parameter.
 
    [**SetDesignTablesCopyDataLock**](#SetDesignTablesCopyDataLock)
  Locks or unlocks the DesignTablesCopyData parameter.
 
    [**SetDesignTablesSynchronizationLock**](#SetDesignTablesSynchronizationLock)
  Locks or unlocks the DesignTablesSynchronization parameter.
 
    [**SetParameterNameSurroundedByTheSymbolLock**](#SetParameterNameSurroundedByTheSymbolLock)
  Locks or unlocks the ParameterNameSurroundedByTheSymbol parameter.
 
    [**SetParameterTreeViewWithFormulaLock**](#SetParameterTreeViewWithFormulaLock)
  Locks or unlocks the ParameterTreeViewWithFormula parameter.
 
    [**SetParameterTreeViewWithValueLock**](#SetParameterTreeViewWithValueLock)
  Locks or unlocks the ParameterTreeViewWithValue parameter.
 
    [**SetRelationsUpdateInPartContextEvaluateDuringUpdateLock**](#SetRelationsUpdateInPartContextEvaluateDuringUpdateLock)
  Locks or unlocks the RelationsUpdateInPartContextEvaluateDuringUpdate parameter.
 
    [**SetRelationsUpdateInPartContextSynchronousRelationsLock**](#SetRelationsUpdateInPartContextSynchronousRelationsLock)
  Locks or unlocks the RelationsUpdateInPartContextSynchronousRelations parameter.

 ## Properties   

   **Parameters:**

     oDesignTablesCopyData
   	**Legal values**:
	  
0 :   default mode for design table : copy data into models
 	  
1 :   default mode for design table : do not copy data into models.

   **Parameters:**

     oDesignTablesSynchronization
   	**Legal values**:
	  
0 :   automatic synchronization at load for design table
 	  
1 :   interactive synchronization at load for design table
 	  
2 :   manual synchronization for design table.

   **Parameters:**

     oParameterNameSurroundedByTheSymbol
   	**Legal values**:
	  
0 :   to see parameter name not surrounded by the symbol "'"
 	  
1 :   to see parameter name surrounded by the symbol "'".

   **Parameters:**

     oParameterTreeViewWithFormula
   	**Legal values**:
	  
0 :   to see parameter tree view without formula
 	  
1 :   to see parameter tree view with formula.

   **Parameters:**

     oParameterTreeViewWithValue
   	**Legal values**:
	  
0 :   to see parameter tree view without value
 	  
1 :   to see parameter tree view with value.

   **Parameters:**

     oRelationsUpdateInPartContextEvaluateDuringUpdate
   	**Legal values**:
	  
0 :   creation of relations not evaluate during update
 	  
1 :   creation of relations evaluate during update.

   **Parameters:**

     oRelationsUpdateInPartContextSynchronousRelations
   	**Legal values**:
	  
0 :   creation of unsynchronous relations
 	  
1 :   creation of synchronous relations.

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

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

---
