# ManufacturingMachinableGeometry (Object)

*** Represents the machinable geometry object.***  

 It is the low-level component of a machinable area.
 
   **See also:** 

---

 ## Property Index
 
    [**Shared**](#Shared)
  Returns or sets the shared state of a ManufacturingMachinableGeometry object.

 ## Method Index
 
    [**AddPointedGeometry**](#AddPointedGeometry)
  Adds a geometry to the pointed geometry list.
 
    [**AddPointedGeometryNotify**](#AddPointedGeometryNotify)
  Adds a geometry to the pointed geometry list (manage notification).
 
    [**AddPointedGeometryWithNoDuplicatedCheck**](#AddPointedGeometryWithNoDuplicatedCheck)
  Adds a geometry to the pointed geometry list with no check on already referenced geometry.
 
    [**AddPointedGeometryWithNoDuplicatedCheckNotify**](#AddPointedGeometryWithNoDuplicatedCheckNotify)
  Adds a geometry to the pointed geometry list with no check on an already referenced geometry.
 
    [**GetAssociatedTPS**](#GetAssociatedTPS)
  Retrieves the Annotation object lists associated with a ManufacturingMachinableGeometry object.
 
    [**GetAssociatedTPSCount**](#GetAssociatedTPSCount)
  Returns the number of Annotation objects attached to a pointed geometry under a ManufacturingMachinableGeometry object.
 
    [**GetDirection**](#GetDirection)
  Retrieves the direction of a pointed geometry under a ManufacturingMachinableGeometry object.
 
    [**GetOrigin**](#GetOrigin)
  Retrieves the origin of a pointed geometry under a ManufacturingMachinableGeometry object.
 
    [**ListPointedGeometry**](#ListPointedGeometry)
  Retrieves a pointed geometry and its product.
 
    [**ListShapesOfPointedGeometry**](#ListShapesOfPointedGeometry)
  Retrieves the pointed shape list.
 
    [**PointedGeometryCount**](#PointedGeometryCount)
  Returns the pointed geometry list count.
 
    [**RemovePointedGeometry**](#RemovePointedGeometry)
  Removes a geometry from the pointed geometry list.

 ## Properties   

 **Example:**
 The following example returns in bState the shared state of
 manufacturing machinable geometry firstMachGeom
 and then sets it to TRUE:


 ## Methods   

   **Parameters:**

     iGeometry
      The geometry to add
 
     iProduct
      The product where the geometry to add is located
 
     iShapes
      The list of shapes (body copied and pasted with links) where the geometry is to be added

 **Example:**
 The following example adds the geometry GeomToAdd of the product ProdOfGeomToAdd to 
 the pointed geometry list of the manufacturing machinable geometry firstMachGeom.


   **Parameters:**

     iGeometry
      The geometry to add
 
     iProduct
      The product where the geometry to add is located
 
     iShapes
      The list of shapes (body copied and pasted with links) where the geometry is to be added
 
     iNotify
      A flag to request whether to send a notification to update the model
   **Legal values**:
   
 **Example:**
 The following example adds the geometry GeomToAdd of the product ProdOfGeomToAdd to 
 the pointed geometry list of the manufacturing machinable geometry firstMachGeom.


   **Parameters:**

     iGeometry
      The geometry to add
 
     iProduct
      The product where the geometry to add is located
 
     iShapes
      The list of shapes (body copied and pasted with links) where the geometry is to be added

 **Example:**
 The following example adds the geometry GeomToAdd of the product ProdOfGeomToAdd to 
 the pointed geometry list of the manufacturing machinable geometry firstMachGeom.


   **Parameters:**

     iGeometry
      The geometry to add
 
     iProduct
      The product where the geometry to add is located
 
     iShapes
      The list of shapes (body copied and pasted with links) where the geometry is to be added
 
     iNotify
      A flag to request whether to send a notification to update the model
   **Legal values**:
   
 **Example:**
 The following example adds the geometry GeomToAdd of the product ProdOfGeomToAdd to 
 the pointed geometry list of the manufacturing machinable geometry firstMachGeom:


   **Parameters:**

     IndexOfPointedGeom
      The index of the pointed geometry among those associated with the ManufacturingMachinableGeometry object
 
     oAnnotationsList
      The retrieved list Annotation objects.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the Annotation object list of the third pointed geometry under
 the manufacturing machinable geometry firstMachGeom in AnnotationList:


   **Parameters:**

     IndexOfPointedGeom
      The index of the pointed geometry
   **Note**: Check that the index you are passing in less than or equal to the
   pointed geometry count retrieved using the 

 method. 
     oAnnotationsListCount
      The number of Annotation objects

 **Example:**
 The following example retrieves the number of Annotation objects attached to the third geometry
 under the manufacturing machinable geometry firstMachGeom in AssociatedTPSCount:


   **Parameters:**

     oX,oY,oZ
      The components of the direction
 
     IndexOfPointedGeom
      The index of the pointed geometry
   **Note**: Check that the index you are passing in less than or equal to the
   pointed geometry count retrieved using the 

 method. 
 
 **Example:**
 The following example retrieves the components of the direction of the third geometry
 under the manufacturing machinable geometry firstMachGeom:


   **Parameters:**

     oX,oY,oZ
      The coordinates of the origin
 
     IndexOfPointedGeom
      The index of the pointed geometry
   **Note**: Check that the index you are passing in less than or equal to the
   pointed geometry count retrieved using the 

 method. 
 
 **Example:**
 The following example retrieves the coordinates of the origin of the third geometry
 under the manufacturing machinable geometry firstMachGeom:


   **Parameters:**

     iIndex
      The index of the pointed geometry and product
 
     oGeometry
      The retrieved geometry
 
     oProduct
      The product of the retrieved geometry
 
     oNbShapes
      The number of shapes of the retrieved geometry

 **Example:**
 The following example retrieves the pointed geometry lists of 
 the manufacturing machinable geometry firstMachGeom in PointedGeometryList
 and in PointedProductsList.
 The arrays must be previously initialized
 using the 

 method. ""


   **Parameters:**

     iIndex
      The index of the pointed geometry and product
 
     oShapes
      The retrieved shape list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the pointed shape list of 
 the manufacturing machinable geometry firstMachGeom in PointedShapesList.


 **Example:**
 The following example retrieves the pointed geometry list count of 
 the manufacturing machinable geometry firstMachGeom in PointedGeometryListSize.


   **Parameters:**

      iIndex
      The index of the geometry to remove

 **Example:**
 The following example removes the third geometry from the pointed geometry list 
 of the manufacturing machinable geometry firstMachGeom:


---
