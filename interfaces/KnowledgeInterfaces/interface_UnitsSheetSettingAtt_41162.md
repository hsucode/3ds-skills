# UnitsSheetSettingAtt (Object)

***   The interface to access a CATIAUnitsSheetSettingAtt.***  

 This interface may be used to read or modify in the CATIA\Tools\Option the settings values
 of Units sheet.---

 ## Property Index
 
    [**DisplayTrailingZeros**](#DisplayTrailingZeros)
  Returns or sets the DisplayTrailingZeros parameter.
 
    [**ExpNotationValuesGreater**](#ExpNotationValuesGreater)
  Returns or sets the ExpNotationValuesGreater parameter.
 
    [**ExpNotationValuesLower**](#ExpNotationValuesLower)
  Returns or sets the ExpNotationValuesLower parameter.
 
    [**ListOfMagnitudes**](#ListOfMagnitudes)
  Returns or sets the ListOfMagnitudes parameter.
 
    [**ListOfMagnitudesSize**](#ListOfMagnitudesSize)
  Returns or sets the ListOfMagnitudesSize parameter.
 
    [**SameDisplay**](#SameDisplay)
  Returns or sets the SameDisplay parameter.

 ## Method Index
 
    [**CommitForUnits**](#CommitForUnits)
  Implements a function from an interface.
 
    [**GetDecimalReadOnly**](#GetDecimalReadOnly)
  Returns the number of decimals for ReadOnly number.
 
    [**GetDecimalReadWrite**](#GetDecimalReadWrite)
  Returns the number of decimals for ReadWrite number.
 
    [**GetDimensionsDisplayInfo**](#GetDimensionsDisplayInfo)
   Retrieves information about the DimensionsDisplay setting parameter.
 
    [**GetDisplayTrailingZerosInfo**](#GetDisplayTrailingZerosInfo)
   Retrieves environment informations for the DisplayTrailingZeros parameter.
 
    [**GetExpNotationValuesGreaterInfo**](#GetExpNotationValuesGreaterInfo)
   Retrieves environment informations for the ExpNotationValuesGreater parameter.
 
    [**GetExpNotationValuesLowerInfo**](#GetExpNotationValuesLowerInfo)
   Retrieves environment informations for the ExpNotationValuesLower parameter.
 
    [**GetListOfMagnitudesInfo**](#GetListOfMagnitudesInfo)
   Retrieves information about the ListOfMagnitudes setting parameter.
 
    [**GetMagnitudeValues**](#GetMagnitudeValues)
  Returns the Magnitude parameters.
 
    [**GetSameDisplayInfo**](#GetSameDisplayInfo)
   Retrieves environment informations for the SameDisplay parameter.
 
    [**ResetToAdminValuesForUnits**](#ResetToAdminValuesForUnits)
  Implements a function from an interface.
 
    [**RollbackForUnits**](#RollbackForUnits)
  Implements a function from an interface.
 
    [**SaveRepositoryForUnits**](#SaveRepositoryForUnits)
  Implements a function from an interface.
 
    [**SetDimensionsDisplayLock**](#SetDimensionsDisplayLock)
   Locks or unlocks the DimensionsDisplay setting parameter.
 
    [**SetDisplayTrailingZerosLock**](#SetDisplayTrailingZerosLock)

    [**SetExpNotationValuesGreaterLock**](#SetExpNotationValuesGreaterLock)

    [**SetExpNotationValuesLowerLock**](#SetExpNotationValuesLowerLock)

    [**SetListOfMagnitudesLock**](#SetListOfMagnitudesLock)
   Locks or unlocks the ListOfMagnitudes setting parameter.
 
    [**SetMagnitudeValues**](#SetMagnitudeValues)
  Sets the Magnitude parameters.
 
    [**SetSameDisplayLock**](#SetSameDisplayLock)

 ## Properties   

   **Parameters:**

     oDisplayTrailingZeros
   	**Legal values**:
	  
0 :   to not display trailing zeros
 	  
1 :   to display trailing zeros.

   **Parameters:**

     oExpNotationValuesGreater
       The minimum value for exponential notation values.

   **Parameters:**

     oExpNotationValuesLower
       The maximum value for exponential notation values.

   **Parameters:**

     oSameDisplay
   	**Legal values**:
	  
0 :   to not display same display
 	  
1 :   to display same display.

 ## Methods   

   **See also:** 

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

   **See also:** 

   **See also:** 

   **See also:** 

   **Deprecated:** 
    V5R15. Use SetDimensionsDisplayLock.
 Locks or unlocks the DisplayTrailingZeros parameter.
 **Role**:Locks or unlocks the DisplayTrailingZeros parameter if it is possible
 in the current administrative context. In user mode this method will always
 return E_FAIL.
 
   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Deprecated:** 
    V5R15. Use SetSameDisplayLock.
 Locks or unlocks the ExpNotationValuesGreater parameter.
 **Role**:Locks or unlocks the ExpNotationValuesGreater parameter if it is possible
 in the current administrative context. In user mode this method will always
 return E_FAIL.
 
   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Deprecated:** 
    V5R15. Use SetDimensionsDisplayLock.
 Locks or unlocks the ExpNotationValuesLower parameter.
 **Role**:Locks or unlocks the ExpNotationValuesLower parameter if it is possible
 in the current administrative context. In user mode this method will always
 return E_FAIL.
 
   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Deprecated:** 
    V5R15. Use SetDimensionsDisplayLock.
 Locks or unlocks the SameDisplay parameter.
 **Role**:Locks or unlocks the SameDisplay parameter if it is possible
 in the current administrative context. In user mode this method will always
 return E_FAIL.
 
   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

---
