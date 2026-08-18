# SfmEndcut (Object)

*** Interface to manage the EndCut on Super Profile.***  

 **Role**:  Allows managing (mainly retreiving parameters)on existing EndCut.
 
   **See also:** 
   , , 

---

 ## Method Index
 
    [**GetConnectionCoordinate**](#GetConnectionCoordinate)
  Gets thelocation of existing endcut.
 
    [**GetEndcutinfo**](#GetEndcutinfo)
  Gets the information on existing Endcut.
 
    [**UpdateConnectionsSet**](#UpdateConnectionsSet)
  Updates the Connection Set.

 ## Methods   

   **Parameters:**

     oCoordinate
    [out]      The Coordinates.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 The example retrieves endcut Coordinates defined on start end.


   **Parameters:**

     oTypeOfEndcut
    [out]      Type of Endcut(Snipe,Trim,Weld).
 
     oNameOfEndcut
    [out]      Name of the Endcut.
 
     oListOfEndcutContexts
    [out]      List of Contexts (Limits) defined for Cutbacks and Contextual Endcuts.
      The list will be empty for custom UDF based endcuts.
 
     oListOfEndcutParams
    [out]      List of Parameters set when defining the Endcut.
 
     oListOfEndCutParamNames
    [out]      List of Parameter Names set when defining the Endcut.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 The example retrieves endcut information.


   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 The example Updates the Connection Set.


---
