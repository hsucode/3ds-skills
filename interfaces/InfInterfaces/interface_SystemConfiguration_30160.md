# SystemConfiguration (Object)

*** Provides abstractions to resources which depend on the platform or the current configuration.***  

---

 ## Property Index
 
    [**OperatingSystem**](#OperatingSystem)
  Returns a string which identifies the operating system on
 which the application is currently running.
 
    [**ProductCount**](#ProductCount)
  Returns the number of product names names currently known to the
 system.
 
    [**Release**](#Release)
  Returns the CATIA release number.
 
    [**ServicePack**](#ServicePack)
  Returns the CATIA service pack number.
 
    [**Version**](#Version)
  Returns the CATIA version number (usually version 5).

 ## Method Index
 
    [**GetProductNames**](#GetProductNames)
  Returns the product names of all the licenses currently known to the
 system.
 
    [**IsProductAuthorized**](#IsProductAuthorized)
  Returns True if the specified product is authorized, False otherwise.

 ## Properties   

   **Parameters:**

     oOperatingSystem
    The operating system identifier.

   **Parameters:**

     oProductCount
    The number of product names currently known to the system.

   **Parameters:**

     oVersion
    The CATIA release number.

   **Parameters:**

     oServicePack
    The CATIA service pack number.

   **Parameters:**

     oVersion
    The CATIA version.

 ## Methods   

   **Parameters:**

     CATSafeArrayVariant
    An properly dimensioned array of strings in which the product names
 will be stored.
 
 **Example:**
 
 This example determines if the first product in the list of
 known product names is authorized.


   **Parameters:**

     iProductName
    The name of the product to check.
 
     oAuthorized
    A boolean which specifies if the product is authorized.

---
