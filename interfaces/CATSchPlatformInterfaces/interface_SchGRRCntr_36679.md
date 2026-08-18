# SchGRRCntr (Object)

***  Manage the graphical representation of a schematic connector.***  

---

 ## Method Index
 
    [**GetSymbol**](#GetSymbol)
  Get the graphical primitive of a connector.
 
    [**RemoveSymbol**](#RemoveSymbol)
  Remove the graphical primitive used as the connector's symbol.
 
    [**SetSymbol**](#SetSymbol)
  Set the symbol or graphics used to represent a connector.

 ## Methods   

   **Parameters:**

     oGRR
      The graphical primitive (ditto) used to represent a connector.
 
     oESymbolType
      Connector symbol type such as: point, point/vector,
   OnOffSheet, LineBoundary.

   Example:  


   **Parameters:**

     iGRRSymbol
      The graphical primitive (detail) to be used as the connector's symbol.
   iGRRSymbol can be NULL if iESymbolType is a point or point/vector.
 
     iESymbolType
      Connector symbol type such as: point, point/vector,
   OnOffSheet, LineBoundary.

   Example:  


---
