# CD5EngineV6R2014x (Object)

*** Represents the ENOVIA V6 Integration Engine, that is to say the entry point to the CATIA/ENOVIA V6 Integration.***  

It allows end user to realize ENOVIA V6 Integration operations such as Connection, Disconnection, Open, Save...
   
Note that all operations performed from this interface are the same as operations available in the  
 ENOVIA V6 menu in CATIA, unless most of them are executed without panel.

   Example:  


---

 ## Method Index
 
    [**CreateSaveOperation**](#CreateSaveOperation)
  Creates the basic Save Operation object.
 
    [**GenerateAutoname**](#GenerateAutoname)
  Generates and gets the Autonames for the given series.
 
    [**GetAutonameSeries**](#GetAutonameSeries)
  Gets the Autoname Series for an input type.

 ## Methods   

   **Parameters:**

     iScope
    The scope of the Save Operation.

   **Returns:** 
    The created Save Operation.
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iAutonameSeries
    The Autoname Series for which we want to generate Autonames.
 
     iCount
    The number of Autonames to be generated.

   **Returns:** 
    The array of generated Autonames.
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iType
    The ENOVIA type of the Object ("CATIA Embedded Component"...).

   **Returns:** 
    The array of Autoname Series.
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


---
