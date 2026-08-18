# Plane (Object)

*** Represents the hybrid shape Plane feature object.***  

 **Role**: Declare  hybrid shape Plane root feature object. 
 All interfaces for different type of Plane derivates HybridShapePlane.
  Use the CATIAHybridShapeFactory to create a HybridShapePlane objects.
 
   **See also:** 

---

 ## Method Index
 
    [**GetFirstAxis**](#GetFirstAxis)
   Returns the coordinates of the first plane axis.
 
    [**GetOrigin**](#GetOrigin)
   Returns the origin of the plane.
 
    [**GetPosition**](#GetPosition)
  Gets the position where the plane is displayed.
 
    [**GetSecondAxis**](#GetSecondAxis)
   Returns the coordinates of the second plane axis.
 
    [**IsARefPlane**](#IsARefPlane)
  Queries whether the plane is a reference plane (fixed axis plane).
 
    [**PutFirstAxis**](#PutFirstAxis)
  Sets the first axis.
 
    [**PutOrigin**](#PutOrigin)
  Sets the origin of the plane.
 
    [**PutSecondAxis**](#PutSecondAxis)
  Sets the coordinates of the second plane axis.
 
    [**RemovePosition**](#RemovePosition)
  Removes reference position of a plane.
 
    [**SetPosition**](#SetPosition)
  Sets the position where the plane is displayed.

 ## Methods   

   **Parameters:**

     oFirstAxis[0]
      The X Coordinate of the first plane axis
   
     oFirstAxis[1]
      The Y Coordinate of the first plane axis
   
     oFirstAxis[2]
      The Z Coordinate of the first plane axis

   **See also:** 

   **Parameters:**

     oOrigin[0]
      The X Coordinate of the plane origin
   
     oOrigin[1]
      The Y Coordinate of the plane origin
   
     oOrigin[2]
      The Z Coordinate of the plane origin

   **See also:** 

   **Parameters:**

     oX
          X coordinates 
 
     oY
          Y coordinates 
 
     oZ
          Z coordinates 

   **Returns:** 
     S_OK if the position has been set before, E_FAIL else.

   **Parameters:**

     oSecondAxis[0]
       The X Coordinate of the second plane axis
   
     oSecondAxis[1]
      The Y Coordinate of the second plane axis
   
     oSecondAxis[2]
      The Z Coordinate of the second plane axis

   **See also:** 

   **Returns:** 
       0 when the plane is a reference plane, 1 else.

   **Parameters:**

     iFirstAxis[0]
      The X Coordinate of the first plane axis
   
     iFirstAxis[1]
      The Y Coordinate of the first plane axis
   
     iFirstAxis[2]
      The Z Coordinate of the first plane axis

   **See also:** 

   **Parameters:**

     iOrigin[0]
      The X Coordinate of the plane origin
   
     iOrigin[1]
      The Y Coordinate of the plane origin
   
     iOrigin[2]
      The Z Coordinate of the plane origin

   **See also:** 

   **Parameters:**

     iSecondAxis[0]
      The X Coordinate of the second plane axis
   
     iSecondAxis[1]
      The Y Coordinate of the second plane axis
   
     iSecondAxis[2]
      The Z Coordinate of the second plane axis

   **See also:** 

   **Parameters:**

     iX
          X coordinates 
 
     iY
          Y coordinates 
 
     iZ
          Z coordinates

---
