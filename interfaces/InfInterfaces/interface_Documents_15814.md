# Documents (Object)

 A collection of all the Document objects currently managed by the
 application.  

 These documents belong to one of the following types:
 PartDocument, ProductDocument, and Drawing.
 
   **See also:** 
   , , 

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a Document object and adds it to the documents collection.
 
    [**Item**](#Item)
  Returns a document using its index or its name from the documents
 collection.
 
    [**NewFrom**](#NewFrom)
  Creates a new document from a document stored in a file.
 
    [**Open**](#Open)
  Opens a document stored in a file.
 
    [**Read**](#Read)
  Reads a document stored in a file.

 ## Methods   

   **Parameters:**

     docType
      The type of the document to create, chosen among:
   
     Part    For PartDocument
     Product For ProductDocument
     Drawing For Drawing

   **Returns:** 
    The created document 
 **Example:**
 
 The following example creates a PartDocument document in the collection
 retrieved in PartDoc.


   **Parameters:**

     iIndex
      The index or the name of the document to retrieve frm
   the collection of documents.
   As a numerics, this index is the rank of the document
   in the collection.
   The index of the first document in the collection is 1, and
   the index of the last document is Count.
   As a string, it is the name you assigned to the document using
   the 

 property. 
   **Returns:** 
    The retrieved document **Example:**
 
 This example retrieves in ThisDoc the fifth document
 in the collection and in ThatDoc the document
 named MyDoc.


   **Parameters:**

       The
    name of the file containing the document.

   **Returns:** 
      The created document.
 **Example:**
 
 The following example creates a new Doc document
 from the contents of the FileToRead file.


   **Parameters:**

     iFileName
      The name of the file containing the document

   **Returns:** 
    The retrieved document **Example:**
 
 The following example opens the Doc document
 contained in the FileToOpen file.


   **Parameters:**

     iFileName
      The name of the file containing the document

   **Returns:** 
    The retrieved document **Example:**
 
 The following example reads the Doc document
 contained in the FileToOpen file.


---
