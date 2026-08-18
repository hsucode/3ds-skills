# ExpertReportObjects (Object)

*** Represents the collection of (succeeded or failed) report objects.***  

---

 ## Property Index
 
    [**CountFail**](#CountFail)
  Returns the number of failed tuples in the failed tuples collection.
 
    [**CountSucceed**](#CountSucceed)
  Returns the number of succeeded tuples in the succeeded tuples collection.

 ## Method Index
 
    [**FailItem**](#FailItem)
  Retrieves a report failed component from a failed tuples collection, using its index or its name from the Check collection.
 
    [**Item**](#Item)
  Retrieves a Report component using its index or its name from the Check collection.
 
    [**SucceedItem**](#SucceedItem)
  Retrieves a report component from a succeeded tuples collection, using its index or its name from the Check collection.

 ## Properties   

 **Example:**
 
 This example retrieves in  ObjectNumber the number of tuples
 currently gathered in MyCollection.


 **Example:**
 
 This example retrieves in  ObjectNumber the number of tuples
 currently gathered in MyCollection.


 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the Report component to retrieve from
   the collection of Report Components.
   As a numerics, this index is the rank of the Report component
   in the collection.
   The index of the first component in the collection is 1, and
   the index of the last component is Count.
   As a string, it is the name you assigned to the component using
   the 

 property or when creating the component. 
   **Returns:** 
    The retrieved Report component

   **Parameters:**

     iIndex
      
   The index or the name of the Report component to retrieve from
   the collection of Report Components.
   As a numerics, this index is the rank of the Report component
   in the collection.
   The index of the first component in the collection is 1, and
   the index of the last component is Count.
   As a string, it is the name you assigned to the component using
   the 

 property or when creating the component.   

   **Returns:** 
    The retrieved Report component

   **Parameters:**

     iIndex
      The index or the name of the Report component to retrieve from
   the collection of Report Components.
   As a numerics, this index is the rank of the Report component
   in the collection.
   The index of the first component in the collection is 1, and
   the index of the last component is Count.
   As a string, it is the name you assigned to the component using
   the 

 property or when creating the component. 
   **Returns:** 
    The retrieved Report component

---
