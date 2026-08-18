# HybridShapeExtrapol (Object)

*** Represents the hybrid shape extrapolation feature object.***  

 **Role**:  To access the data of the hybrid shape affinity feature object.
 The hybrid shape extrapolation feature object is created by using an element
 (a curve or a surface), a boundary of this element (a point in case of curve
 extrapolation or a curve in case of surface extrapolation), and a limit 
 (which can be specified by a length or a limit element).

 The continuity between the extrapolated element and the extrapolation can be 
 either tangent continuity or curvature continuity.

 The extrapolation can be assembled or not with the extrapolated curve or surface.
 In case of surface extrapolation, extrapolation borders can be:  
 
   - Normal to the boundary of the extrapolated surface
   Tangent to the edges of the extrapolated surface, that are adjacent to 
   the boundary
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeExtrapol object.
 
   **See also:** 

---

 ## Property Index
 
    [**BorderType**](#BorderType)
  Returns or sets the border type of extrapolation.
 
    [**Boundary**](#Boundary)
  This method is left available for compatibility reasons but it is preferable to use the GetBoundary method instead.
 
    [**ConstantLengthMode**](#ConstantLengthMode)
  Returns or sets the constant distance mode in case of Length extrapolation limit.
 
    [**ContinuityType**](#ContinuityType)
  This method is left available for compatibility reasons but it is preferable to use the GetContinuityType method instead.
 
    [**ElemToExtrapol**](#ElemToExtrapol)
  Returns or sets the curve or surface to extrapolate.
 
    [**ElemUntil**](#ElemUntil)
  This method is left available for compatibility reasons but it is preferable to use the GetElemUntil method instead.
 
    [**ExtendEdgesMode**](#ExtendEdgesMode)
  Returns or sets the extension of extrapolated edges mode.
 
    [**ExtrapolBothSidesIdentically**](#ExtrapolBothSidesIdentically)
  Returns or sets the the boolean telling if the second side is extrapolated according to the first side's settings or to its own ones.
 
    [**Length**](#Length)
  This method is left available for compatibility reasons but it is preferable to use the GetLength method instead.
 
    [**LimitType**](#LimitType)
  This method is left available for compatibility reasons but it is preferable to use the GetLimitType method instead.
 
    [**PropagationMode**](#PropagationMode)
  Returns or sets the propagation mode.
 
    [**Support**](#Support)
  Returns or sets the support surface.

 ## Method Index
 
    [**GetBoundary**](#GetBoundary)
  Returns or sets the iPos-th boundary of an extrapolated curve or surface from which extrapolation begins.
 
    [**GetContinuityType**](#GetContinuityType)
  Returns or sets the continuity type between extrapolated element and extrapolation at the iPos-th boundary.
 
    [**GetElemUntil**](#GetElemUntil)
  Returns or sets the surface or volume specifying the limit of the extrapolation that begins from the iPos-th boundary.
 
    [**GetInternalEdgesElement**](#GetInternalEdgesElement)
  Gets an element in the list of internal elements (vertex or edges).
 
    [**GetLength**](#GetLength)
  Returns or sets the length specifying the limit of the extrapolation that begins from the iPos-th boundary.
 
    [**GetLimitType**](#GetLimitType)
  Returns or sets the limit type of the extrapolation that begins from the iPos-th boundary.
 
    [**GetNumberOfExtrapolations**](#GetNumberOfExtrapolations)
  Returns the number of extrapolations set.
 
    [**IsAssemble**](#IsAssemble)
  Retrieves whether extrapolation is assembled with extrapolated curve or surface.
 
    [**RemoveAllExtrapolationsExceptTheFirstOne**](#RemoveAllExtrapolationsExceptTheFirstOne)
  Removes all extrapolations that may have been set, except the first one.
 
    [**RemoveAllInternalEdgesElement**](#RemoveAllInternalEdgesElement)
  Removes all internal elements.
 
    [**RemoveExtrapolation**](#RemoveExtrapolation)
  Removes the iPos-th extrapolation that has been set.
 
    [**SetAssemble**](#SetAssemble)
  Sets whether extrapolation is to be assembled with extrapolated curve or surface.
 
    [**SetBoundary**](#SetBoundary)
  
    [**SetContinuityType**](#SetContinuityType)
  
    [**SetElemUntil**](#SetElemUntil)
  
    [**SetLength**](#SetLength)
  Do not use this method.
 
    [**SetLengthD**](#SetLengthD)
  
    [**SetLimitType**](#SetLimitType)
 
 ## Properties   

 ## Methods   

   **Parameters:**

     oInternalElement
          internal element
   
     iPos
          position of internal element to be retrieved.

   **Parameters:**

     oAssemble
       The assemble option
   **True** when the extrapolation is assembled with extrapolated curve or surface,
   and **False** otherwise

   **Parameters:**

     iAssemble
       The assemble option
   **True** when the extrapolation is to be assembled with extrapolated curve or surface,
   and **False** otherwise.
