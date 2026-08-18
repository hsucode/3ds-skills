# PCBHoleAndPattern (Object)

*** ***  

---

 ## Property Index
 
    [**AssociatedPartName**](#AssociatedPartName)
  Allow to get and set the Associated Part  
 of a hole
 The possible values are : 
    the name of the instance of component in which the hole is defined.
 
    [**HoleOwner**](#HoleOwner)
  Allow to get and set the Operating power rating of a component
 The possible value are MCAD,ECAD, UNOWNED

    [**HoleType**](#HoleType)
  Allow to get and set the function of the hole 
 The differents values are :
    PIN if the hole is associated with a component pin
    VIA if the hole is associated with  a conductive via
    MTG if the hole is used for mounting purposes
    TOOL if the hole is used for tooling purposes
    Other  ( User defined ) 

    [**PlatingStyle**](#PlatingStyle)
  Allow to get and set the Plating Style of a hole
  The possible values are : PTH, NPTH 

 ## Properties   

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

   **Returns:** 
              The result of the method:
         S_OK if succeeded
         E_FAIL if failed

---
