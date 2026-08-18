# SchAppObjectFactory2 (Object)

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
 
    [**AppCreateRouteWithInfo**](#AppCreateRouteWithInfo)
  Create an Application Route object with application information.
 
    [**AppCreateZone**](#AppCreateZone)
  Create an Application Zone object.

 ## Methods   

   **Parameters:**

     iAppCompClassType
      Class type of the Application Component reference.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     oAppComp
      The new Application Component object created (CATISchAppComponent
   interface pointer).

   Example:  


   **Parameters:**

     iAppCntnClassType
      Class type of the Application Connection object.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     oAppConnection
      The new Application Connection object created (CATISchAppConnection
   interface pointer).

   Example:  


   **Parameters:**

     iAppGroupClassType
      Class type of the Application Group object.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     oAppGroup
      The new Application Group object created (CATISchAppGroup
   interface pointer).

   Example:  


   **Parameters:**

     iAppRouteClassType
      Class type of the Application Route object.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     iLogLineID
      The logical line ID that will contain the new route.
   This is an optional input. If could be NULL.
 
     oAppRoute
      The new Application Route object created (CATISchAppRoute
   interface pointer).

   Example:  


   **Parameters:**

     iAppRouteRef
      Route reference to creaet the output route from
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     iLogLineID
      The logical line ID that will contain the new route.
   This is an optional input. If could be NULL.
 
     oAppRoute
      The new Application Route object created (CATISchAppRoute
   interface pointer).

   Example:  


   **Parameters:**

     iAppRouteClassType
      Class type of the Application Route object.
 
     iAppInfo
      Application data pointer
 
     oAppRoute
      The new Application Route object created (CATISchAppRoute
   interface pointer).

   Example:  


   **Parameters:**

     iAppZoneClassType
      Class type of the Application Zone object.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     oAppZone
      The new Application Zone object created (CATISchAppZone
   interface pointer).

   Example:  


---
