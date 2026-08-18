# Constraints (Object)

 A collection of all geometric constraints set on a part, a sketch,
 or a product.  

 A constraint collection is created with default values for its properties
 (such as value, orientation, etc.). Use the constraint properties 
 edition services to set them to appropriate values after constraint
 creation.
 
   **See also:** 

---

 ## Property Index
 
    [**BrokenConstraintsCount**](#BrokenConstraintsCount)
  Returns the number of broken constraints from the Constraints collection.
 
    [**UnUpdatedConstraintsCount**](#UnUpdatedConstraintsCount)
  Returns the number of unupdated constraints from the Constraints
 collection.

 ## Method Index
 
    [**AddBiEltCst**](#AddBiEltCst)
  Creates a new constraint applying to two geometric elements
 and adds it to the Constraints collection.
 
    [**AddMonoEltCst**](#AddMonoEltCst)
  Creates a new constraint applying to a single geometric element
 and adds it to the Constraints collection.
 
    [**AddTriEltCst**](#AddTriEltCst)
  Creates a new constraint applying to three geometric elements
 and adds it to the Constraints collection.
 
    [**Item**](#Item)
  Returns a constraint using its index or its name from the Constraints
 collection.
 
    [**Remove**](#Remove)
  Removes a constraint from the Constraints collection.

 ## Properties   

 **Example:**
 The following example retrieves in BknCstNum
 the number of broken constraints from the
 myListofConstraints collection of constraints:


 **Example:**
 The following example retrieves in UnUpdCstNum
 the number of unupdated constraints from the
 myListofConstraints collection of constraints:


 ## Methods   

   **Parameters:**

     iCstType
      The constraint type
 
     iFirstElem
      The first constrained geometric element  

   The following 

 object is supported:    
. 
     iSecondElem
      The second constrained geometric element  

   The following 
 object is supported:    
. 
 
 **Example:**
 
 This example adds  the NewCst tangency constraint in a sketch,
 between the two circles c1 and c2
 using the value 4 for catCstTypeTangency.


   **Parameters:**

     iCstType
      The constraint type
 
     iElem
      The constrained geometric element  

 The following 

 object is supported:    
. 
 
 **Example:**
 
 This example creates the reference constraint NewCst to a part,
 stating that 
 the P1 point should remain fixed with respect to the part's
 origin elements using the value 0 for catCstTypeReference,
 and adds it to the cstList collection.


   **Parameters:**

     iCstType
      The constraint type
 
     iFirstElem
      The first constrained geometric element  

   The following 

 object is supported:    
. 
     iSecondElem
      The second constrained geometric element  

   The following 
 object is supported:    
. 
     iThirdElem
      The third constrained geometric element  

   The following 
 object is supported:    
. 
 
 **Example:**
 
 This example adds symCst symmetry constraint in a part,
 stating that the cylinders cyl1 and cyl2 are
 symmetric with respect to the plane symPlane using the
 value 15 for catCstTypeSymmetry.


   **Parameters:**

     iIndex
      The index or the name of the constraint to retrieve frm
   the collection of constraints.
   As a numerics, this index is the rank of the constraint
   in the collection.
   The index of the first constraint in the collection is 1, and
   the index of the last constraint is Count.
   As a string, it is the name you assigned to the constraint using
   the 

 property. 
   **Returns:** 
    The retrieved constraint 
 **Example:**
 
 This example retrieves in cst1 the first constraint
 in the collection and in cst2 the constraint Constraint.2. 


   **Parameters:**

     iIndex
      The index or the name of the constraint to remove from the Constraints
   collection.
   As a numerics, this index is the rank of the constraint
   in the collection.
   The index of the first constraint in the collection is 1, and
   the index of the last constraint is Count.
   As a string, it is the name you assigned to the constraint using
   the 

 property. 
 
 **Example:**
 
 This example removes the last constraint in the collection. 


---
