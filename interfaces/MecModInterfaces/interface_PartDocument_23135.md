# PartDocument (Object)

*** Represents the Document object for parts.***  

 **Role**:
 When a PartDocument object is created, a Part object is also created.
 This Part object is the root object  of the Part structure.
  A reference Product object is also created in each PartDocument. It is used to access Publications,
 PartNumber.
 
   **See also:** 
   , 

---

 ## Property Index
 
    [**Part**](#Part)
  Returns the root Part object from the current part document.
 
    [**Product**](#Product)
  Returns the root Product object from the current part document.

 ## Properties   

 **Example:**
 The following example retrieves in RootPart the root Part
 object of the active document, assumed to be a part document:


 **Example:**
 The following example retrieves in RootProd the root Product
 object of the active document, assumed to be a part document:


---
