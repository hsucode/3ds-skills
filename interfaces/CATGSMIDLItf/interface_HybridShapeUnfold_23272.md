# HybridShapeUnfold (Object)

*** Represents the hybrid shape Unfold feature object.***  

 **Role**: To access the data of the hybrid shape Unfold feature object.
 This data includes:
 
 - The shell to unfold
 - The edges to tear
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeUnfold object.
 
   **See also:** 

---

 ## Property Index
 
    [**DirectionToUnfold**](#DirectionToUnfold)
  Returns or sets the direction to unfold.
 
    [**EdgeToTearPositioningOrientation**](#EdgeToTearPositioningOrientation)
  Returns or sets the positioning orientation when the reference origin is located on an edge to tear.
 
    [**OriginToUnfold**](#OriginToUnfold)
  Returns or sets the origin to unfold.
 
    [**SurfaceToUnfold**](#SurfaceToUnfold)
  Returns or sets the surface to unfold.
 
    [**SurfaceType**](#SurfaceType)
  Returns or sets the type of surface to unfold.
 
    [**TargetOrientationMode**](#TargetOrientationMode)
  Returns or sets the mode for target surface orientation.
 
    [**TargetPlane**](#TargetPlane)
  Returns or sets the target plane.

 ## Method Index
 
    [**AddEdgeToTear**](#AddEdgeToTear)
  Adds an edge to tear.
 
    [**AddElementToTransfer**](#AddElementToTransfer)
  Appends an element to transfer.
 
    [**GetEdgeToTear**](#GetEdgeToTear)
  Retrieves an element used by the hybrid shape unfold feature object.
 
    [**GetElementToTransfer**](#GetElementToTransfer)
  Gets an element to transfer.
 
    [**RemoveEdgeToTear**](#RemoveEdgeToTear)
  Removes an element used by the hybrid shape unfold feature object.
 
    [**RemoveElementToTransfer**](#RemoveElementToTransfer)
  Remove an elements to transfer.
 
    [**ReplaceElementsToTransfer**](#ReplaceElementsToTransfer)
  Replace an elements to transfer.

 ## Properties   

 ## Methods   

   **Parameters:**

     iEdge
   		The edge to tear to add to the hybrid shape feature object.
   
Sub-element(s) supported (see 

 object):  
 
 **Examples**:
 
 The following example adds the `iElement` feature object to the 
 `HybridShapeUnfold` object.


   **Parameters:**

     iElement
         Specification to transfer 
   
     iTypeOfTransfer
         type of tranfer
      
      - 0= No transfer mode specified  
      - 1= Folded to unfolded 
      - 2= Unfolded to folded 

   **Parameters:**

     iRank
   		The rank of the element to read.
 
 **Examples**:
 
 The following example gets the `oElement` feature object of the 
 `HybridShapeUnfold` object at the position `iRank`.


   **Parameters:**

     iRank
         the position of the specification to get
   
     opElement
         Specification to transfer 
   
     oTypeOfTransfer
         type of tranfer
      
      - 0= No transfer mode specified  
      - 1= Folded to unfolded 
      - 2= Unfolded to folded 

   **Parameters:**

     iRank
   		The rank of the element to remove.
 
 **Examples**:
 
 The following example removes the feature object from the 
 `HybridShapeUnfold` object at the position `iRank`.


   **Parameters:**

     iRank
         the position of the specification to remove

   **Parameters:**

     iRank
         the position of the specification to replace 
   
     iElement
         the specification to transfer to append.

---
