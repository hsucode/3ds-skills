# MachiningProcess (Object)

 MachiningProcess defines a set of properties and methods to apply a Machining Process 
 to a geometrical feature (design or manufacturing).  

 It refers to a Machining Process
 which has been defined in the Machining Process view of a CATProcess file
 In the VB macro, be sure that the **active document** is the **target document** where are located
 the insertion level and where the instantiated activities will be created
---

 ## Property Index
 
    [**InsertionLevel**](#InsertionLevel)
  This property defines the insertion level in the program receiving the resulting operations.

 ## Method Index
 
    [**GetActivities**](#GetActivities)
  This method gets the Manufacturing Activities referenced by the Machining Process.
 
    [**InsertActivity**](#InsertActivity)
  This method creates and inserts a Manufacturing Activity in the Machining Process.
 
    [**Instantiate**](#Instantiate)
  This method enables to apply a Machining Process to an any feature.
 
    [**InstantiateInProductContext**](#InstantiateInProductContext)
  This method enables to apply a Machining Process to a given feature by taking into account
 the product from which it belongs to.

 ## Properties   

 **Example:**
 The following example sets the InsertionLevel property to the first  
 Manufacturing Program as ManufacturingActivity Activity for the mpReference
 MachiningProcess which will be used for the Machining Process application:


 ## Methods   

   **Parameters:**

     oMfgActivities
      The Manufacturing Activities list

   **Parameters:**

     iActivityType
      The activity to be created type
 
     iReferencedActivity
      The insertion level in the machining process: the machining process itself to insert 
   at the beginning of the Machining Process
 
     oManufacturingActivity
      The inserted activity

 **Example:**
 The following example executes the InsertActivity method to add a drilling operation to
  the mpReference MachiningProcess 


 **Example:**
 The following example executes the Instantiate method to apply the  
  mpReference MachiningProcess to a DesignFeature selected feature


   **Parameters:**

     iFeature
      The feature on which the Machining Process is instantiated
 
     iProduct
      The product containing the feature. 

 **Example:**
 The following example executes the Instantiate method to apply the  
  mpReference MachiningProcess to a iDesignFeature selected feature


---
