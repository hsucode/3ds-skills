# ABQBoundaryConditions (Object)

   The collection of Abaqus boundary condition objects attached to

,
, and
 object.

 ## Method Index

    [**Add**](#Add)
  Creates a new Abaqus boundary condition and adds it to the collection of Abaqus boundary conditions.

    [**Item**](#Item)
  Returns an Abaqus boundary condition using its index or its name from the

    [**Remove**](#Remove)
  Removes an Abaqus boundary condition using its index or its name from the collection of boundary conditions.

 ## Methods

 Creates a new Abaqus boundary condition and adds it to the collection of Abaqus boundary conditions.

   **Parameters:**

     iBoundaryType
       The type of the boundary condition to create.
 **
Legal values**:

  "ABQClamp"
   "ABQDisplacementBC"
   "ABQTemperatureBC"

   **Returns:**
    oBoundaryCondition    The Abaqus boundary condition object that was created.
 The following example creates a clamp boundary condition in the ABQBoundaryConditions collection:

 Returns an Abaqus boundary condition using its index or its name from the
 collection.

   **Parameters:**

     iIndex
      The index or the name of the Abaqus boundary condition to retrieve from
   the collection of Abaqus boundary conditions.
   If the index is a number, it specifies the rank of the Abaqus boundary condition
   in the collection. The index of the first Abaqus boundary condition in the collection is 1,
   and the index of the last boundary condition is Count.
   If the index is a string, it specifies the name you assigned to the boundary condition using
   the CATIACollection::Name property.

   **Returns:**
    The specified
.

 Removes an Abaqus boundary condition using its index or its name from the collection of boundary conditions.

   **Parameters:**

     iIndex
      The index or the name of the Abaqus boundary condition to retrieve from
   the collection of Abaqus boundary conditions.
   If the index is a number, it specifies the rank of the Abaqus boundary condition
   in the collection. The index of the first Abaqus boundary condition in the collection is 1,
   and the index of the last boundary condition is Count.
   If the index is a string, it specifies the name you assigned to the boundary condition using
   the CATIACollection::Name property.
