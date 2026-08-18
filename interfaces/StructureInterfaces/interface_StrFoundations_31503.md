# StrFoundations (Object)

 A collection of the Foundation objects contained in a given
 Product object of a ProductDocument object.  

 A Product object aggregates zero or one Foundations collection.
 This collection is retrieved using the  method of the product. 

   Example:  


---

 ## Method Index
 
    [**Item**](#Item)
  Returns a Foundation from its index in the Foundations collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index of the Foundation to retrieve in the collection of Foundations.
   This index can either be the rank of the Foundation in the collection
   or the name you assign to the Foundation.
   As a numerics, this index is the rank of the Foundation 
   in the collection.
   The index of the first Foundation in the collection is 1, and
   the index of the last Foundation is Count.
   As a string, it is the name you assigned to the Foundation using
   the 

 property  
   **Returns:** 
    The retrieved Foundation 
   Example:  


---
