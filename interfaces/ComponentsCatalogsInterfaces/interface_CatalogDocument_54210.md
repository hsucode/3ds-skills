# CatalogDocument (Object)

*** Represents the Document object for catalog.***  

 **Role**: A catalog document references data (documents: CATPart..., features, etc) organized as a tree: the nodes are called chapters and
 the leaves are called descriptions. Each description may reference a document (CATPart...) and couples of keyword + value.
 The keywords are defined at the parent chapter level.  

 A catalog may reference parametric Parts. In that case, the Part is associated with a Design Table.
 A Design Table is a file (text file, Excel document) that contains named columns and rows.
 Each row corresponds to a description, and each column may correspond to a keyword.  

 Refer to CATIA V5 Documentation, Component Catalog Editor and to CAA V5 Encyclopedia, Document, Catalog.---

 ## Method Index
 
    [**CreateCatalogFromLibrary**](#CreateCatalogFromLibrary)
  Creates a catalog from a V4 library.
 
    [**CreateCatalogFromcsv**](#CreateCatalogFromcsv)
  Creates a catalog from a csv file.
 
    [**CreateChapterFromDesignTable**](#CreateChapterFromDesignTable)
  Creates a chapter in the current catalog document where keywords 
 correspond to parameters of the Design Table and add the descriptions
 corresponding to whole configurations of the Design Table.

 ## Methods   

   **Parameters:**

     iLibraryPath
      The V4 library path.
 
     iProjectPath
      The V4 project path.
 
     iCatalogPath
      The new catalog path.
 
     iTablePath
      The mapping table path.
 
     iConvFormat
      0: As Specification  

   1: As Result
 
     iBatchMode
      0: As Specification  

   1: As Result
 
     iBatchMode
      0: Create the V5 documents  

   1: Simulate: the V5 documents are not created  

   2: If the previous migration has failed, continue since this point.

   **Parameters:**

     iInitData
      The csv (Comma Separated Values) file path.
 
     iNewCatalog
      The new catalog path.

 **Example:**
 
 This example creates a catalog from a csv file.


   **Parameters:**

     iChapterName
      The name of the new chapter.
 
     iDocumentContainingDT
      The path of the Design Table.

 **Example:**
 
 This example creates a catalog and a chapter is added from a Design Table.


---
