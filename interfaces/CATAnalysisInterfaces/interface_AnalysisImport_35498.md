# AnalysisImport (Object)

***   The interface to access a CATIAAnalysisExport***  

---

 ## Method Index
 
    [**AddSupport**](#AddSupport)
  AddSupport for loads import if needed.
 
    [**ImportDisp**](#ImportDisp)
  Import displacements from a CATAnalysisExport file.
 
    [**ImportForce**](#ImportForce)
  Import loads from a CATAnalysisExport file.

 ## Methods   

   **Parameters:**

     iManager
             The Analysis manager.  
) 
     iProductSupport
      Product of the geometrical support.  
) 
     iSupports
            Geometrical support.  
)

   **Parameters:**

     iFatherCase
      case where Displacements will be exported.  
) 
     iFullPath
        The full path of the file.  
) 
     iManager
         analysis manager where the disp is exported.  
) 
     iAxis
            The user axis system to be taken into account.  
)

   **Parameters:**

     iFatherCase
      case where loads will be exported.  
) 
     iFullPath
        The full path of the file.  
) 
     iManager
         analysis manager where the disp is exported.  
) 
     iAxis
            The user axis system to be taken into account.  
)

---
