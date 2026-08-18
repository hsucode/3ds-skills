# LightSources (Object)

*** A collection of all the LightSource objects.***  

 This collection is currently managed by a  object.
---

 ## Method Index
 
    [**Add**](#Add)
  Adds a new light source to the LightSources collection.
 
    [**Item**](#Item)
  Returns a light source from its index in the LightSources collection.
 
    [**Remove**](#Remove)
  Removes a light source from the LightSources collection.

 ## Methods   

 **Example:**
 
 The following adds a light source to the collection 
 attached to the active viewer.
 This viewer must be a @see Viewer3D object.


   **Parameters:**

     iIndex
      The index of the light source to retrieve in the collection of
   light sources.
   Compared with other collections, you cannot use the name of the
   light source as argument.

   **Returns:** 
    The retrieved light source 
 
 **Example:**
 
 The following example returns in MyLightSource the sixth
 light source in the collection.


   **Parameters:**

     iIndex
      The index of the light source to remove.
   Compared with other collections, you cannot use the name of the
   light source as argument.

 **Example:**
 
 The following example removes the second light source
 in the collection attached to the active viewer.
 This viewer must be a 

 object. ""


---
