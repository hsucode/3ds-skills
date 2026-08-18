# AnalysisMeshPart (Object)

***   The interface to access a CATIAAnalysisMeshPart.***  

---

 ## Property Index
 
    [**Activity**](#Activity)
  Returns the activity of an meshpart.
 
    [**AnalysisMeshLocalSpecifications**](#AnalysisMeshLocalSpecifications)
  Returns the local specification collection from the meshpart analysis.

 ## Method Index
 
    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Creates a new support and add it to the support description of the mesh part.
 
    [**AddSupportFromReference**](#AddSupportFromReference)
  Creates a new support and add it to the support description of the mesh part.
 
    [**SetGlobalSpecification**](#SetGlobalSpecification)
  Sets the value corresponding to the given global specification.
 
    [**SetMeshPartsToCapture**](#SetMeshPartsToCapture)
  Set the list of candidate **Mesh Parts** for capture.
 
    [**SetSpecificationFromPublication**](#SetSpecificationFromPublication)
  Adds the geometric value corresponding to the given global specification.
 
    [**SetSpecificationFromReference**](#SetSpecificationFromReference)
  Set the geometric value corresponding to the given global specification.

 ## Properties   

   **Parameters:**

     oActivity
    **Legal values**:
 FALSE**Mesh Part** is not active.
 TRUE**Mesh Part** is active.

 ## Methods   

   **Parameters:**

     iProduct
     the CATIA Product that represent the object to linked.  
 
     iPublication
     the CATIA Publication that represent the the geometry to meshed.  

   **See also:** 
   , 

   **Parameters:**

     iProduct
     the CATIA Product that represent the object to linked.  
 
     iSupport
     the CATIA Reference that represent the geometry to meshed.  

   **See also:** 
   , 

   **Parameters:**

     iName
     The identifier if the global specification.  
 
     iValue
     The value of the global specification.  

   **Parameters:**

     iMeshParts
      Safe array of mesh parts.  

   **Returns:** 
      An HRESULT.
   **Legal values**:
   S_OKOperation successfull.
   E_FAILOperation failed.

   **Parameters:**

     iName
     The identifier if the global specification.  
 
     iProduct
     the CATIA Product that represent the object to linked.  
 
     iPublication
     the CATIA Publication that represent the the geometry to meshed.  

   **See also:** 
   , 
     iMode
      The mode used to valuate the publication global specification.
   **Legal values**: 
   0the global specification is defined as a single reference.
   1the global specification is added to exising references.

   **Parameters:**

     iName
     The identifier if the global specification.  
 
     iProduct
     the CATIA Product that represent the object to linked.  
 
     iSupport
     the CATIA Reference that represent the geometry to meshed.  

   **See also:** 
   , 
     iMode
      The mode used to valuate the reference global specification.
   **Legal values**: 
   0the global specification is defined as a single reference.
   1the global specification is added to exising references.

---
