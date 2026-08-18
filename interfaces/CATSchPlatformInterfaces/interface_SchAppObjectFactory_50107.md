# SchAppObjectFactory (Object)

***  Application factory to create application objects.***  

---

 ## Method Index
 
    [**AppCreateCompRef**](#AppCreateCompRef)
  Create an Application Component reference.
 
    [**AppCreateConnection**](#AppCreateConnection)
  Create an Application Connection object.
 
    [**AppCreateGroup**](#AppCreateGroup)
  Create an Application Group object.
 
    [**AppCreateRoute**](#AppCreateRoute)
  Create an Application Route object.
 
    [**AppCreateRouteFromRef**](#AppCreateRouteFromRef)
  Create an Application Route object with a specific reference.
 
    [**AppCreateZone**](#AppCreateZone)
  Create an Application Zone object.

 ## Methods   

   **Parameters:**

     iAppCompClassType
      Class type of the Application Component reference.
 
     oAppComp
      The new Application Component object created (CATISchAppComponent
   interface pointer).

   Example:  


   **Parameters:**

     iAppCntnClassType
      Class type of the Application Connection object.
 
     oAppConnection
      The new Application Connection object created (CATISchAppConnection
   interface pointer).

   Example:  


   **Parameters:**

     iAppGroupClassType
      Class type of the Application Group object.
 
     oAppGroup
      The new Application Group object created (CATISchAppGroup
   interface pointer).

   Example:  


   **Parameters:**

     iAppRouteClassType
      Class type of the Application Route object.
 
     oAppRoute
      The new Application Route object created (CATISchAppRoute
   interface pointer).
 
     iLogLineID
      The logical line ID that will contain the new route.
   This is an optional input.

   Example:  


   **Parameters:**

     iAppRouteRef
      Route reference to creaet the output route from
 
     oAppRoute
      The new Application Route object created (CATISchAppRoute
   interface pointer).
 
     iLogLineID
      The logical line ID that will contain the new route.
   This is an optional input.

   Example:  


   **Parameters:**

     iAppZoneClassType
      Class type of the Application Zone object.
 
     oAppZone
      The new Application Zone object created (CATISchAppZone
   interface pointer).

   Example:  


---
