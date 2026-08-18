# AssemblyFeatures (Object)

*** A collection of all the AssemblyFeature objects of a product.***  

   **See also:** 

---

 ## Method Index
 
    [**AddAssemblyAdd**](#AddAssemblyAdd)
  Creates a new AssemblyBoolean object by adding a body to the assembly.
 
    [**AddAssemblyHole**](#AddAssemblyHole)
  Creates a new AssemblyHole object.
 
    [**AddAssemblyPocket**](#AddAssemblyPocket)
  Creates a new AssemblyPocket object.
 
    [**AddAssemblyRemove**](#AddAssemblyRemove)
  Creates a new AssemblyBoolean object by removing a body from the assembly.
 
    [**AddAssemblySplit**](#AddAssemblySplit)
  Creates a new AssemblySplit object.
 
    [**Item**](#Item)
  Returns an AssemblyFeature object using its index or its name from the AssemblyFeatures
 collection.
 
    [**Remove**](#Remove)
  Removes an AssemblyFeature object from the AssemblyFeatures collection.

 ## Methods   

   **Parameters:**

     iBody
      The body to add
 
     iBodyComp
      The component that contains the body to add
 
     iComponent
      The component with respect to which the AssemblyBoolean object to create
   will be positioned

   **Returns:** 
    The created 
 object 
 **Example:**
 
 This example creates the `addBody` AssemblyBoolean object in the
 `assemblyFeats` collection using a body referenced as
 `bodyToAdd` contained in the `bodyToAddComp`
 component,
 and positioned with respect to the `positioningComp` component.


   **Parameters:**

     iSketch
      The sketch defining the hole reference plane and anchor point.

   This sketch must contain a single point that defines the hole axis: 
   the hole axis in 3D passes through that point and is normal to the 
   sketch plane.
 
     iSketchComp
      The component that contains the sketch
 
     iDepth
      The hole depth
 
     iComponent
      The component with respect to which the AssemblyHole object to create
   will be positioned

   **Returns:** 
    The created 
 object 
 **Example:**
 
 This example creates the `hole` AssemblyHole object in the
 `assemblyFeats` collection using a sketch referenced as
 `holeSketch` contained in the `holeSketchComp`
 component, with a depth of 60mm,
 and positioned with respect to the `positioningComp` component.


   **Parameters:**

     iSketch
      The sketch defining the pocket base
 
     iSketchComp
      The component that contains the sketch
 
     iDepth
      The pocket depth
 
     iComponent
      The component with respect to which the AssemblyPocket object to create
   will be positioned

   **Returns:** 
    The created 
 object 
 **Example:**
 
 This example creates the `pocket` AssemblyPocket object in the
 `assemblyFeats` collection using a sketch referenced as
 `pocketSketch` contained in the `pocketSketchComp`
 component, with a depth of 20mm,
 and positioned with respect to the `positioningComp` component.


   **Parameters:**

     iBody
      The body to remove
 
     iBodyComp
      The component that contains the body to remove
 
     iComponent
      The component with respect to which the AssemblyBoolean object to create
   will be positioned

   **Returns:** 
    The created 
 object 
 **Example:**
 
 This example creates the `removeBody` AssemblyBoolean object in the
 `assemblyFeats` collection using a body referenced as
 `bodyToRemove` contained in the `bodyToRemoveComp`
 component,
 and positioned with respect to the `positioningComp` component.


   **Parameters:**

     iSplittingElement
      The face or plane that will split the current body
 
     iSplittingElemComp
      The component that contains the splitting element
 
     iSplitSide
      The specification for which side of the current body should be kept
   at the end of the split operation
 
     iComponent
      The component with respect to which the AssemblySplit object to create
   will be positioned

   **Returns:** 
    The created 
 object 
 **Example:**
 
 This example creates the `splitByPlane` AssemblySplit object in the
 `assemblyFeats` collection using a plane referenced as
 `splittingPlane` contained in the `splittingComp`
 component, in such a way that the material to remove be
 the one located in the direction of the `splittingPlane` normal vector,
 and positioned with respect to the `positioningComp` component.


   **Parameters:**

     iIndex
      The index or the name of the AssemblyFeature object to retrieve from
   the AssemblyFeatures collection.
   As a numerics, this index is the rank of the AssemblyFeature object
   in the collection.
   The index of the first AssemblyFeature object in the collection is 1, and
   the index of the last AssemblyFeature object is Count.
   As a string, it is the name you assigned to the AssemblyFeature object using
   the 

 property. 
   **Returns:** 
    The retrieved AssemblyFeature object 
 **Example:**
 
 This example retrieves the last item in the assemblyFeats collection. 


   **Parameters:**

     iIndex
      The index or the name of the AssemblyFeature object to remove from the AssemblyFeatures
   collection.
   As a numerics, this index is the rank of the AssemblyFeature object
   in the collection.
   The index of the first AssemblyFeature object in the collection is 1, and
   the index of the last AssemblyFeature object is Count.
   As a string, it is the name you assigned to the AssemblyFeature object using
   the 

 property. 
 **Example:**
 
 This example removes the last AssemblyFeature object in the assemblyFeats
 collection.


---
