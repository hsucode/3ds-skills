# UserSurfaces (Object)

*** ***  

---

 ## Method Index
 
    [**Generate**](#Generate)
  Use this method in a Part.
 
    [**GenerateInAProductCtx**](#GenerateInAProductCtx)
  Use this method in a Product.
 
    [**Item**](#Item)
  Find a user surface inside the collection.
 
    [**MakeUserSurfaceNode**](#MakeUserSurfaceNode)
  Usefull to create a User Surface Node from two others User Surface.
 
    [**MakeUserSurfaceNode2**](#MakeUserSurfaceNode2)
  Usefull to create a User Surface Node from a list of User Surfaces.

 ## Methods   

   **Parameters:**

     iSupport
      The first reference that will support the user surface

   **Returns:** 
      The created user surface
 
 **Example:**
 
 The following example creates a user surface names NewUserSurf
 from the reference Ref
 in the Surfaces collection of the rootPart part
 in the partDoc part document. 


   **Parameters:**

     iProduct
      The level on which you want to create annotation (part or product).
 
     iProdInst
      The product instance where there is the geometry.
 
     iSupport
      The first reference that will support the user surface

   **Returns:** 
      The created user surface

   **Parameters:**

     iIndex
      The position of the users surface in the collection

   **Returns:** 
      The user surface that is in the iIndex position in the collection

   **Parameters:**

     iFirstUserSurf
      The first User Surface to use.
 
     iSecondUserSurf
      The second User Surface to use.

   **Returns:** 
      The created user surface

   **Parameters:**

     iListOfUserSurfaces
      The list User Surfaces to use.

   **Returns:** 
      The created user surface

---
