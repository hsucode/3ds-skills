# ArrWorkbench (Object)

*** Returns the Arrangement Workbench.***  

 ** Role: **
 Use this interface to manage the ArrNomenclatureTree object,
 create Arrangement objects (such as ArrangementArea, ArrangementRun etc).---

 ## Property Index
 
    [**ArrNomenclatureTree**](#ArrNomenclatureTree)
  Returns the ArrNomenclatureTree.

 ## Method Index
 
    [**AddNomenclatureTree**](#AddNomenclatureTree)
  This method allows the user to add a nomenclature tree if the get_ArrNomenclatureTree
 returns a Return code of E_FAIL.
 
    [**ConvertArrangementProductToProduct**](#ConvertArrangementProductToProduct)
  This method converts an ArrangementProduct back to a Product.
 
    [**ConvertProductToArrangementProduct**](#ConvertProductToArrangementProduct)
  This method converts a Product to an ArrangementProduct.
 
    [**FindInterface**](#FindInterface)
  This method returns a interface handle as specified by the input interface name and the
 input interface handle.

 ## Properties   

 ## Methods   

   **Parameters:**

       iArrProduct
             Input ArrangementProduct to be converted.

   **Returns:** 
     oProduct    As CATIAProduct          Converted Product.
 
   **See also:** 

   **Parameters:**

      iProduct
            Input Product to be converted.

   **Returns:** 
    oArrProduct         Converted ArrangementProduct.
 
   **See also:** 

   **Parameters:**

     iInterfaceName
      interface name to search for ("CATIAxxxx")
 
     iObject
      The object to search for the required interface.

   **Returns:** 
    oInterfaceFound   interface handle found

---
