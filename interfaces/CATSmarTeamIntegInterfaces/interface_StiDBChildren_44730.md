# StiDBChildren (Object)

*** Represents all the Children of a CATIAStiDBItem.***  

For each Child, we are able to retrieve its associated CATIAStiDBItem and the Link Type (between itself and its father).
   
It should be represented as the following Correspondance Table { Child Number / CATIAStiDBItem / Link Type}.

   Example:  

 
   **See also:** 

---

 ## Property Index
 
    [**Count**](#Count)
  Returns the Number of Children currently gathered in CATIAStiDBChildren.

 ## Method Index
 
    [**Item**](#Item)
  Returns the CATIAStiDBItem from its index in the CATIAStiDBChildren.
 
    [**LinkType**](#LinkType)
  Returns the Link Type from its index in the CATIAStiDBChildren.

 ## Properties   

   **Returns:** 
       This output corresponds to the Children Number of a CATIAStiDBItem.
 
   Example:  


 ## Methods   

   **Parameters:**

     iIndex
      This input corresponds to the Index of the CATIAStiDBItem to retrieve from the CATIAStiDBChildren.
   This index is the rank of the CATIAStiDBItem in the CATIAStiDBChildren -list of all the Children of a CATIAStiDBItem.
   The index of the first CATIAStiDBItem is '1' and the index of the last CATIAStiDBItem is 'Count'.

   **Returns:** 
       This ouptut corresponds to the retrieved CATIAStiDBItem from its index.
 
   Example:  


   **Parameters:**

     iIndex
      This input corresponds to the index of the Link Type to retrieve from the CATIAStiDBChildren.
   This index is the rank of the Link Type in the CATIAStiDBChildren.
   The index of the first Link Type is '1' and the index of the last Link Type is 'Count'.

   **Returns:** 
       This ouptut corresponds to the retrieved Link Type from its index.
 
   Example:  


---
