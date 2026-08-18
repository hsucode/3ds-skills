# FunctScripts (Object)

***   The interface to access a set of Functional Scripts.***  

 It is managed on a Functional Element, thru the GenerativeKnowledge Facet Manager (GKW).---

 ## Method Index
 
    [**Create**](#Create)
  Create a FunctScript.
 
    [**Delete**](#Delete)
  Delete a FunctScript.
 
    [**Elem**](#Elem)
  Returns an association using its index or its name from the Scripts
 collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the Script to retrieve from
   the collection of Scripts.
   As a numerics, this index is the rank of the Script
   in the collection.
   The index of the first Script in the collection is 1, and
   the index of the last Script is Count.
   As a string, it is the name you assigned to the Script using
   the 

 property. 
   **Returns:** 
    The retrieved Script **Example:**
 
 This example retrieves in Act1 the fifth Script
 in the collection and in Act2 the Script
 named Moves.


---
