# OrderedGeometricalSet (Object)

*** The object is an ordered geometrical set.***  

 The ordered geometrical set manages a set of hybrid shapes,
 a set of bodies and a set of ordered geometrical sets.

 It belongs to the  collection of a 
   or 
 object.
---

 ## Property Index
 
    [**Bodies**](#Bodies)
  Returns the ordered geometrical set's Bodies collection.
 
    [**HybridShapes**](#HybridShapes)
  Returns the list of hybrid shapes included in the ordered geometrical set.
 
    [**OrderedGeometricalSets**](#OrderedGeometricalSets)
  Returns the ordered geometrical set's OrderedGeometricalSets collection.
 
    [**OrderedSketches**](#OrderedSketches)
  Returns the ordered geometrical set's Sketches collection.

 ## Method Index
 
    [**InsertHybridShape**](#InsertHybridShape)
  Inserts a hybrid shape to the ordered geometrical set.

 ## Properties   

 **Example:**
 The following example returns in bodyColl the collection
 of bodies of the ordered geometrical set OrderedGeometricalSet1 :


   **Returns:** 
    oHybridShapes   The list of hybrid shapes in the ordered geometrical set (@see CATIAHybridShapes  

   for more information).
 
 **Example:**
 The following example returns in HybridShapes1 the list of   
 
 hybrid shapes in the ordered geometrical setOrderedGeometricalSet1:


 **Example:**
 The following example returns in OrderedGeometricalSetColl the collection
 of  ordered geometrical set of the ordered geometrical set OrderedGeometricalSet1 :


 **Example:**
 The following example returns in sketchesCollection the collection
 of sketches of an ordered geometrical set :


 ## Methods   

   **Parameters:**

     iHybridShape
      The hybrid shape to insert.

 **Example:**
 
 This example inserts the hybrid shape HybridShape1
 to the ordered geometrical set OrderedGeometricalSet1:


---
