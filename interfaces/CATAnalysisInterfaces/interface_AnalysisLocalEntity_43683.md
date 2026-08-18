# AnalysisLocalEntity (Object)

*** Represent the  analysis local entity object.***  

 This class provides services to describe a analysis entity. 
 It represents some local preprocessing activities.  
---

 ## Property Index
 
    [**AnalysisImages**](#AnalysisImages)
  Returns the analysis images collection associated with an analysis entity.
 
    [**AnalysisSupports**](#AnalysisSupports)
  Returns the list of Analysis Supports (Selection of geometrical or mesh 
 entities) which define the area on which the analysis is applied on.
 
    [**BasicComponents**](#BasicComponents)
  Returns the basic components collection associated with an analysis entity.
 
    [**Type**](#Type)
  Returns the type of the analysis Entity.

 ## Method Index
 
    [**AddSupportFromConstraint**](#AddSupportFromConstraint)
  Creates a new support and add it to the description of the Analysis Entity.
 
    [**AddSupportFromProduct**](#AddSupportFromProduct)
  Creates a new support and add it to the description of the Analysis Entity.
 
    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Creates a new support and add it to the description of the Analysis Entity.
 
    [**AddSupportFromReference**](#AddSupportFromReference)
  Creates a new support and add it to the description of the Analysis Entity.
 
    [**GetReference**](#GetReference)
  Returns the reference corresponding to the given component.
 
    [**GetValue**](#GetValue)
  Returns the value corresponding to the given component.
 
    [**SetReference**](#SetReference)
  Sets the reference corresponding to the given component.
 
    [**SetValue**](#SetValue)
  Sets the value corresponding to the given component.

 ## Properties   

   **Returns:** 
    a collection of  CATIAAnalysisImages. 
   Example:  


   **Returns:** 
    a collection of  CATIABasicComponents. 
   Example:  


   **Returns:** 
    The string that represent the analysis entity type.

 ## Methods   

   **Parameters:**

     iConstraintProduct
     the CATIA Product of the Constraint.  
 
     iConstraint
    the CATIA Constraint that represent the object to linked.  

   **See also:** 
   , 

   **Parameters:**

     iProduct
     the CATIA Product that represent the object to linked.  
 
     iSupport
     the CATIA Reference that represent the object to linked.  

   **See also:** 
   , 

   **Parameters:**

     iProduct
     the CATIA Product that represent the object to linked.  
 
     iPublication
     the CATIA Publication that represent the object to linked.  

   **See also:** 
   , 

   **Parameters:**

     iReference
     the CATIA Reference that represent the object to linked. This identification,  may locate the instance of the object  

     iSupport
     the CATIA Reference that represent the object to linked.  

   **See also:** 

   **Parameters:**

     iComponent
     The identifier if the basic component.  
 
     iLabel
     The label of the block containing the value.  
 
     iLineIndex
     The line index of the value.  
 
     iColumnIndex
     The column index of the value.  
 
     iLayerIndex
     The layer index of the value.  

   **Parameters:**

     iComponent
     The identifier if the basic component.  
 
     iLabel
     The label of the block containing the value.  
 
     iLineIndex
     The line index of the value.  
 
     iColumnIndex
     The column index of the value.  
 
     iLayerIndex
     The layer index of the value.  

   **Parameters:**

     iComponent
     The identifier if the basic component.  
 
     iLabel
     The label of the block containing the value.  
 
     iLineIndex
     The line index of the value.  
 
     iColumnIndex
     The column index of the value.  
 
     iLayerIndex
     The layer index of the value.  
 If the the component has a single value, assign 0 to the 3 parameters.

   **Parameters:**

     iComponent
     The identifier if the basic component.  
 
     iLabel
     The label of the block containing the value.  
 
     iLineIndex
     The line index of the value.  
 
     iColumnIndex
     The column index of the value.  
 
     iLayerIndex
     The layer index of the value.  
 If the the component has a single value, assign 0 to the 3 parameters.

   Example:  


---
