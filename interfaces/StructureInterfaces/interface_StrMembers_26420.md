# StrMembers (Object)

 A collection of the Member objects contained in a given
 Product object of a ProductDocument object.  

 A Product object aggregates zero or one Members collection.
 This collection is retrieved using the  method of the product. 

 **Example:**
 
 The following example retrieves the member collection from the
 oProduct Product.

---

 ## Method Index
 
    [**Item**](#Item)
  Returns a member from its index in the Members collection.
 
    [**Remove**](#Remove)
  Removes a member from the Members collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index of the member to retrieve in the collection of members.
   This index can either be the rank of the member in the collection
   or the name you assign to the member.
   As a numerics, this index is the rank of the member 
   in the collection.
   The index of the first member in the collection is 1, and
   the index of the last member is Count.
   As a string, it is the name you assigned to the member using
   the 

 property  
   **Returns:** 
    The retrieved member 
   Example:  


   **Parameters:**

     iIndex
      The index of the member to remove.
   This index can either be the rank of the member in the collection
   or the name you assigned to the member.
   As a numerics, this index is the rank of the member 
   in the collection.
   The index of the first member in the collection is 1, and
   the index of the last member is Count.
   As a string, it is the name you assigned to the member using
   the 

 property  
   Example:  


---
