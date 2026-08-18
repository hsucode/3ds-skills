# PCBWorkbench (Object)

***   Interface to access  Circuit Board Design workbench object.***  

---

 ## Method Index
 
    [**CreateBoard**](#CreateBoard)
  Allows to create a Board.
 
    [**CreateComponent**](#CreateComponent)
  Allows to create a Component.
 
    [**CreatePanel**](#CreatePanel)
  Allows to create a panel.
 
    [**GetRootProduct**](#GetRootProduct)
   Allows to get the root product of a document.

 ## Methods   

   **Parameters:**

     iRoot
     Root product of the Part to extend
 
     oBoard
     The board created

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

   **Parameters:**

     iRoot
     Root product of the Part to extend
 
     iElecPackageNumber
    The package number used to valuate the component attribute
 
     iElecPartNumber
    The part number used to valuate the part number of the component
 
     iElecType
     The Type of the component to create : ELECTRICAL or MECHANICAL
 
     oComponent
     The Component created

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

   **Parameters:**

     iRoot
     Root product of the Part to extend
 
     oPanel
     The panel created

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

   **Parameters:**

     doc
    The document to scan
 
     oRoot
    The root product of the document scanned

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

---
