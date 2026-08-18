# Body (Object)

 The object that manages a sequence of shapes, a set of sketches,
 a set of hybrid bodies, a set of ordered geometrical sets and a set of hybrid shapes.  

 It belongs to the  collection of a 
   or 
 object.
---

 ## Property Index
 
    [**HybridBodies**](#HybridBodies)
  Returns the body's HybridBodies collection.
 
    [**HybridShapes**](#HybridShapes)
  Returns the list of hybrid shapes included in the body.
 
    [**InBooleanOperation**](#InBooleanOperation)
  Returns True if the body is involved in a boolean operation, else returns False.
 
    [**OrderedGeometricalSets**](#OrderedGeometricalSets)
  Returns the body's OrderedGeometricalSets collection.
 
    [**Shapes**](#Shapes)
  Returns the body's Shapes collection.
 
    [**Sketches**](#Sketches)
  Returns the body's Sketches collection.

 ## Method Index
 
    [**InsertHybridShape**](#InsertHybridShape)
  Insert a hybrid shape to the body.

 ## Properties   

 **Example:**
 The following example returns in hybridBodyColl the collection
 of hybrid bodies of the main body of partDoc
 part document:


   **Returns:** 
    oHybridShapes   The list of hybrid shapes in the body (@see CATIAHybridShapes  

   for more information).
 
 **Example:**
 The following example returns in HybridShapes1 the list of   
 
 hybrid shapes in the body Body1:


 **Example:**
 The following example returns in operated True if the body body1belongs to a 
 boolean operation.


 **Example:**
 The following example returns in skColl the collection
 of sketches of the main body of partDoc
 part document:


 ## Methods   

   **Parameters:**

     iHybriShape
      The hybrid shape to insert.

 **Example:**
 
 This example inserts the hybrid shape HybridShape1
 to the body Body1:


---
