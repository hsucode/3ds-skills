# SchAppCntrDocLink (Object)

***  Manage a schematic connector.***  

---

 ## Method Index
 
    [**AppGetLink**](#AppGetLink)

    [**AppGetLinkedDocs**](#AppGetLinkedDocs)
  Get a list of linked connectors, their documents' names, uuids, and
 'open in session' statuses, and a publication name of the connectors.
 
    [**AppIsLinkable**](#AppIsLinkable)
  Query whether this connector and input connector can be linked.
 
    [**AppLink**](#AppLink)
  Create an external link to another connector.
 
    [**AppLinkInit**](#AppLinkInit)
  Publish this connector to make it available for linking.
 
    [**AppOpenLinkedDoc**](#AppOpenLinkedDoc)
  Open a linked document.
 
    [**AppUnLink**](#AppUnLink)
  Remove external link to another connector.

 ## Methods   

   **Deprecated:** 
    V5R18 
 Use 
 instead. Get a list of linked connector(s) and its document names or publication
 name.
 
   **Parameters:**

     oLCntrs
      A list of connectors that are linked to this connector.
 
     oLDocumentNames
      A list of document names containing the linked connector.
 
     oPublicationName
      The publication name of the connector(s) linked to this connector.

   Example:  


   **Parameters:**

     oPublicationName
      The publication name of the connector(s) linked to this connector.
 
     oLDocumentName
      A list of document names of the documents containing the linked connector(s).
 
     oLDocumentUuid
      A list of document UUIDs of the documents containing the linked connector(s).
 
     oLOpenStatus
      A list of integer flags specifying whether a linked document is open 
   in the session or not (1 - yes; 0 - no).
 
     oLCntr
      A list of connectors that are linked to this connector.

   Example:  


   **Parameters:**

     iSchConnector
      The connector to link to.
 
     oBYes
      If TRUE, connectors can be linked.

   Example:  


   **Parameters:**

     iSchConnector
      The connector to link to.

   Example:  


   **Parameters:**

     iPublicationName
      The publication name of connector.

   Example:  


   **Parameters:**

     iDocumentName
      Name of the document (from oLDocumentName list in AppGetLinkedDocs).
 
     iDocumentUuid
      Uuid of the document (from oLDocumentUuid list in AppGetLinkedDocs).
 
     oDocument
      Pointer to the document.

   Example:  


   **Parameters:**

     iUnpublish
      iUnpublish = 0, do not delete publication connector (default)
   iUnpublish > 0, delete publication connector

   Example:  


---
