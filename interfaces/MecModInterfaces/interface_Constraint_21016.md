# Constraint (Object)

 A geometric constraint set for geometric elements of a part, a sketch,
 or a product.  

---

 ## Property Index
 
    [**AngleSector**](#AngleSector)
  Returns or sets the constraint angle (or angular) sector.
 
    [**Dimension**](#Dimension)
  Returns the constraint dimension.
 
    [**DistanceConfig**](#DistanceConfig)
  Returns or sets the distance constraint configuration.
 
    [**DistanceDirection**](#DistanceDirection)
  Returns or sets the distance constraint direction.
 
    [**Mode**](#Mode)
  Returns or sets the constraint driving  mode.
 
    [**Orientation**](#Orientation)
  Returns or sets the constraint orientation.
 
    [**ReferenceAxis**](#ReferenceAxis)
  Returns or sets the constraint reference axis.
 
    [**ReferenceType**](#ReferenceType)
  Returns or sets the constraint reference type.
 
    [**Side**](#Side)
  Returns or sets the constraint side.
 
    [**Status**](#Status)
  Returns the constraint status.
 
    [**Type**](#Type)
  Returns the  constraint type.

 ## Method Index
 
    [**Activate**](#Activate)
  Unsuppresses a constraint for the update process.
 
    [**Deactivate**](#Deactivate)
  Suppresses the constraint from being updated.
 
    [**GetConstraintElement**](#GetConstraintElement)
  Reads an element of a constraint.
 
    [**GetConstraintVisuLocation**](#GetConstraintVisuLocation)
  Returns the constraint visualisation location.
 
    [**IsInactive**](#IsInactive)
  Indicates whether a constraint is suppressed from the update process.
 
    [**SetConstraintElement**](#SetConstraintElement)
  Replaces an element of a constraint.
 
    [**SetConstraintVisuLocation**](#SetConstraintVisuLocation)
  Sets a new location for the constraint visualization.

 ## Properties   

   **Parameters:**

     AngleSector=0
       The default sector of a constraint.      
        Dimension.Value = angle 
        Orientation     = catCstOrientSame
        Side            = catCstSidePositive
 
     AngleSector=1
           Dimension.Value = angle-180 if angle>180
                         abs(angle)+180 otherwise
        Orientation     = catCstOrientOpposite
        Side            = catCstSidePositive
 
     AngleSector=2
           Dimension.Value = abs(540-angle) if angle>180
                         180-fabs(angle) otherwise
        Orientation     = catCstOrientOpposite
        Side            = catCstSideNegative
 
     AngleSector=3
           Dimension.Value = 360-abs(angle)
        Orientation     = catCstOrientSame
        Side            = catCstSideNegative

 **Example:**
 The following example retrieves in angleSector
 the angle sector of the angleCst angle constraint
 and then changes the angle sector


 **Example:**
 The following example returns in cstDimension the dimension 
 of the firstCst constraint:


 **Example:**
 The following example retrieves in distCstConfig
 the configuration of the distCst distance constraint:


 **Example:**
 The following example retrieves in distCstDirection
 the configuration of the distCst distance constraint:


 **Example:**
 The following example retrieves in currentMode
 the driving mode for the distCst distance constraint: 


 **Example:**
 The following example retrieves the in distCstOrient
 the orientation of the distCst distance constraint:


 **Example:**
 The following example retrieves in refAxis the reference
 axis for the axisPerpCst AxisPerpendicular constraint: 


 **Example:**
 The following example applies to the reference constraint refCst2
 the reference type of the constraint refCst1. 


 **Example:**
 The following example retrieves in distCstSide the side
 of the distCst distance constraint: 


 **Example:**
 The following example retrieves the status of the distCst
 distance constraint. 


 **Example:**
 The following example returns in cstType the type 
 of the firstCst constraint:


 ## Methods   

 **Example:**
 The following example deactivates the tangencyCst constraint
 from being updated:


   **Parameters:**

      iElementNumber
      The number of the element of the constraint to be read.
   (1 for the first element,2 for the second, 3 for the third).
   Notice it must not exceed the total number of elements of the constraint.
   (eg : not allowed to read the third element of a tangency).

      oCurrentElement
      An element of the constraint.

 **Example:**
 The following example reads the first element of a constraint


   **Parameters:**

     oAnchorPoint
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the point where the constraint value 
   is displayed.
 
     oAnchorVector
        A Safe Array made up of 3 doubles : X, Y, Z, representing the 
   vector normal to the plane onto which the constraint value 
   is displayed. 

 **Example:**
 The following example retrieves in anchorPt the anchor point
 of the tangencyCst tangency constraint:


   **Parameters:**

      iElementNumber
      The number of the element of the constraint to replace.
   (1 for the first element,2 for the second, 3 for the third).

      iNewElement
      A new element of the constraint.

 **Example:**
 The following example changes the second element of a constraint


   **Parameters:**

      iNewX
      The new value for the constraint anchor point X coordinate
 
      iNewY
      The new value for the constraint anchor point Y coordinate
 
      iNewZ
      The new value for the constraint anchor point Z coordinate

 **Example:**
 The following example changes the anchor point coordinates to 10,0,0


---
