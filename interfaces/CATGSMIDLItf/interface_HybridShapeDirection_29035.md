# HybridShapeDirection (Object)

*** Represents the hybrid shape direction feature object.***  

 **Role**: To access the data of the hybrid shape direction feature object.
 A direction can be specified using:
 
 - A line: the direction is tangent to the line
 - A plane: the direction is normal to the plane
 - Its components
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeDirection object.
 
   **See also:** 

---

 ## Property Index
 
    [**Object**](#Object)
  Returns or sets the object that specifies the direction.
 
    [**RefAxisSystem**](#RefAxisSystem)
  Returns or Sets the reference Axis System for Direction feature.
 
    [**Type**](#Type)
  Returns the direction type.

 ## Method Index
 
    [**DirectionSpecification**](#DirectionSpecification)
  Queries the direction specification status.
 
    [**GetX**](#GetX)
  Returns the direction X component.
 
    [**GetXVal**](#GetXVal)
  Returns the direction X component as Double.
 
    [**GetY**](#GetY)
  Returns the direction Y component.
 
    [**GetYVal**](#GetYVal)
  Returns the direction Y component as Double.
 
    [**GetZ**](#GetZ)
  Returns the direction Z component.
 
    [**GetZVal**](#GetZVal)
  Returns the direction Z component as Double.

 ## Properties   

   **Parameters:**

     oObject
       The object (a line or a plane) that specifies the direction  

Sub-element(s) supported (see 

 object):  
, 
 or 
.

 ## Methods   

   **Parameters:**

     oDir
          direction specification =  0 : Direction is not specified.
                              =  1 : Direction is specified and is valid.
                              = -1 : Direction is specified but is not valid.

   **Parameters:**

     oCoordinates
       The direction X component

   **Parameters:**

     oX
       The direction X component

   **Parameters:**

     oCoordinates
       The direction Y component

   **Parameters:**

     oY
       The direction Y component

   **Parameters:**

     oCoordinates
       The direction Z component

   **Parameters:**

     oZ
      The direction Z component

---
