# Distance (Object)

***   Represents the Distance object.***  

 The Distance object is a specification of a distance computation between products or groups of products.---

 ## Property Index
 
    [**Accuracy**](#Accuracy)
  Returns or sets the accuracy value for the computation.
 
    [**AnnotatedViews**](#AnnotatedViews)
  Returns the AnnotatedViews collection of the distance.
 
    [**ComputationType**](#ComputationType)
  Returns or sets the computation type for the computation.
 
    [**FirstGroup**](#FirstGroup)
  Returns or sets the first group used by the computation.
 
    [**FirstProduct**](#FirstProduct)
  Returns the product belonging to the first group that realizes the minimum distance.
 
    [**IsDefined**](#IsDefined)
  Returns a diagnosis on the distance.
 
    [**Marker3Ds**](#Marker3Ds)
  Returns the Marker3Ds collection of the distance.
 
    [**MaximumDistance**](#MaximumDistance)
  Returns or sets the maximum distance value for the computation (valid only for band analysis).
 
    [**MeasureType**](#MeasureType)
  Returns or sets the type of distance that will be calculated.
 
    [**MinimumDistance**](#MinimumDistance)
  Returns or sets the minimum distance value for the computation (valid only for band analysis).
 
    [**SecondGroup**](#SecondGroup)
  Returns or sets the second group used by the computation.
 
    [**SecondProduct**](#SecondProduct)
  Returns the product belonging to the second group that realizes the minimum distance.
 
    [**Value**](#Value)
  Returns the distance value.

 ## Method Index
 
    [**Compute**](#Compute)
  Computes the distance.
 
    [**GetFirstPointCoordinates**](#GetFirstPointCoordinates)
  Retrieves the coordinates of the point belonging to the first product, which realizes the distance.
 
    [**GetSecondPointCoordinates**](#GetSecondPointCoordinates)
  Retrieves the coordinates of the point belonging to the second product, which realizes the distance.

 ## Properties   

 ## Methods   

   **Parameters:**

     oCoordinates
       The coordinates of the point
    
    oCoordinates(0) is the X coordinate
    oCoordinates(1) is the Y coordinate
    oCoordinates(2) is the Z coordinate

   Example:  


   **Parameters:**

     oCoordinates
       The coordinates of the point
    
    oCoordinates(0) is the X coordinate
    oCoordinates(1) is the Y coordinate
    oCoordinates(2) is the Z coordinate

   Example:  


---
