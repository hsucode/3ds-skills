# ABQDisplayGroups (Object)

***   The collection of display groups under the abaqus analysis case***

 ## Method Index

    [**Item**](#Item)
  Returns an display group using its index or its name from the

 ## Methods

 Returns an display group using its index or its name from the
 collection.

   **Parameters:**

     iIndex
      The index or the name of the display group to retrieve from
   the collection of display groups.
   If the index is a number, it specifies the rank of the display group
   in the collection. The index of the first display group in the collection is 1,
   and the index of the last display group is Count.
   If the index is a string, it specifies the name you assigned to the display group using
   the CATIACollection::Name property.

   **Returns:**
    The specified
.
