# HybridBody (Object)

*** The object is a hybrid body.***  

 The hybrid body manages a set of geometric elements, a set of hybrid shapes,
 a set of bodies and a set of hybrid bodies.

 It belongs to the  collection of a 
 or @ref CATIABody  or 
 object.
---

 ## Property Index
 
    [**Bodies**](#Bodies)
  Returns the hybrid body's Bodies collection.
 
    [**GeometricElements**](#GeometricElements)
  Returns the list of geometrical elements included in the hybrid body.
 
    [**HybridBodies**](#HybridBodies)
  Returns the hybrid body's HybridBodies collection.
 
    [**HybridShapes**](#HybridShapes)
  Returns the list of hybrid shapes included in the hybrid body.
 
    [**HybridSketches**](#HybridSketches)
  Returns the hybrid body's Sketches collection.

 ## Method Index
 
    [**AppendHybridShape**](#AppendHybridShape)
  Appends a hybrid shape to the hybrid body.

 ## Properties   

 **Example:**
 The following example returns in bodyColl the collection
 of bodies of the hybrid body hybridBody :


   **Returns:** 
    oGeometricElements   The list of geometric elements in the hybrid body (@see CATIAGeometricElements  

   for more information).
 
 **Example:**
 The following example returns in geometricElements the list of  
 
 geometrical elements in the Hybrid body hybridBody:


 **Example:**
 The following example returns in hybridBodyColl the collection
 of hybrid bodies of the hybrid body hybridBody :


   **Returns:** 
    oHybridShapes   The list of hybrid shapes in the hybrid body (@see CATIAHybridShapes  

   for more information).
 
 **Example:**
 The following example returns in hybridShapes the list of   
 
 hybrid shapes in the hybrid body hybridBody:


 **Example:**
 The following example returns in skColl the collection
 of sketches of a hybrid body :


 ## Methods   

   **Parameters:**

     iHybriShape
      The hybrid shape to append.

 **Example:**
 
 This example appends the hybrid shape hybridShape
 to the hybrid body hybridBody:


---
