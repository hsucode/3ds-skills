# Sketch (Object)

*** The Sketch is a 2D based element comprising constrained 2D geometrical elements.***  

 The Sketch is created by giving a 2D support.---

 ## Property Index
 
    [**AbsoluteAxis**](#AbsoluteAxis)
  Returns the 2D absolute axis of the sketch.
 
    [**CenterLine**](#CenterLine)
  Returns the geometric 2D line defined as the center line of the sketch.
 
    [**Constraints**](#Constraints)
  Returns the list of constraints included in the sketch.
 
    [**Factory2D**](#Factory2D)
  Returns the 2D factory of the sketch.
 
    [**GeometricElements**](#GeometricElements)
  Returns the list of geometrical elements included in the sketch.

 ## Method Index
 
    [**CloseEdition**](#CloseEdition)
   Closes the Sketch Edition.
 
    [**Evaluate**](#Evaluate)
   Evaluate the constraint system of the sketch

    [**GetAbsoluteAxisData**](#GetAbsoluteAxisData)
  Returns the sketch axis coordinates in 3D space.
 
    [**InverseOrientation**](#InverseOrientation)
   Inverse Orientation Of Sketch

    [**OpenEdition**](#OpenEdition)
   Opens the Sketch Edition.
 
    [**SetAbsoluteAxisData**](#SetAbsoluteAxisData)
  Sets the absolute axis of the sketch in 3D space.

 ## Properties   

   **Returns:** 
    oAxis   The absolute axis of the sketch (@see CATIAAxis2D for more information).
 
 **Example:**
 The following example places in myAxis the absolute axis  

 of the sketch mySketch:


   **Returns:** 
    oLine   The center line of the sketch(@see CATIALine2D for more information).
 
 **Example:**
 The following example returns in myCenterLine the center line  

 in the sketch mySketch:


   **Returns:** 
    oConstraints   The list of constraints in the sketch (@see CATIAConstraints  

   for more information).
 
 **Example:**
 The following example returns in colConstraint the list of constraints  

 in the sketch mySketch:


   **Returns:** 
    oFactory   The 2D geometrical factory of the sketch (@see CATIAFactory2D  

   for more information).
 
 **Example:**
 The following example returns in my2DFactory the 2D factory  

 of the sketch mySketch:


   **Returns:** 
    oGeometricElements   The list of geometric elements in the sketch (@see CATIAGeometricElements  

   for more information).
 
 **Example:**
 The following example returns in colGeometry the list of geometrical  

 elements in the sketch mySketch:


 ## Methods   

 **Example:**
 The following example closes the edition of the sketch mySketch:


   **Returns:** 
    oAxisData   The matrix of the axis in 3D space.
 
 **Example:**
 The following example reads the coordinates of the axis  

 of the sketch mySketch:


   **Returns:** 
    oFactory  Returns the 2D FACTORY.
 
 **Example:**
 The following example opens edition on the sketch mySketch  

 and places the factory in my2DFactory:


   **Parameters:**

     oAxisData
   	 The matrix comprises 9 doubles, the first 3 being the coordinates  

   of the axis origin, the next 3 being those of the horizontal axis,  

   and the last 3 those of the vertical axis of the absolute axis.

---
