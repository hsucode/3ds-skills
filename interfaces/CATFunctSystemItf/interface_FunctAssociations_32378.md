# FunctAssociations (Object)

***   The interface to access a set of Functional Associations.***  

 It is managed on a Functional Element, thru the MultiRep Facet Manager (MRM).---

 ## Method Index
 
    [**Create**](#Create)
  Create a FunctAssociation.
 
    [**Delete**](#Delete)
  Delete a FunctAssociation.
 
    [**Elem**](#Elem)
  Returns an association using its index or its name from the associations
 collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the association to retrieve from
   the collection of associations.
   As a numerics, this index is the rank of the association
   in the collection.
   The index of the first association in the collection is 1, and
   the index of the last association is Count.
   As a string, it is the name you assigned to the association using
   the 

 property. 
   **Returns:** 
    The retrieved association **Example:**
 
 This example retrieves in Act1 the fifth association
 in the collection and in Act2 the association
 named Moves.


---
