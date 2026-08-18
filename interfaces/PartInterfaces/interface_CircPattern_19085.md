# CircPattern (Object)

*** Represents the circular pattern.***  

 The shape is duplicated along concentric circles to build crowns.
 A linear repartition object defines the duplication along radial
 directions, thus determining the number of crowns.
 An angular repartition object defines the duplication on the crowns.
 
   **See also:** 
   , 

---

 ## Property Index
 
    [**AngularDirectionRow**](#AngularDirectionRow)
  Returns the position of the shape to be copied along the
 angular direction.
 
    [**AngularRepartition**](#AngularRepartition)
  Returns the angular repartition.
 
    [**CircularPatternParameters**](#CircularPatternParameters)
  Returns or sets the circular pattern parameters required to define the pattern.
 
    [**RadialAlignment**](#RadialAlignment)
  Returns or sets whether the copied shapes
 should be rotated or radial aligned
 with respect to the original one.
 
    [**RadialDirectionRow**](#RadialDirectionRow)
  Returns the position of the shape to be copied along the
 radial direction.
 
    [**RadialRepartition**](#RadialRepartition)
  Returns the radial repartition.
 
    [**RotationOrientation**](#RotationOrientation)
  Returns or sets whether the shapes are copied clockwise
 on the crowns with respect to the rotation axis direction.

 ## Method Index
 
    [**GetRotationAxis**](#GetRotationAxis)
  Returns the rotation axis.
 
    [**GetRotationCenter**](#GetRotationCenter)
  Returns the rotation center if the user defined it.
 
    [**SetInstanceAngularSpacing**](#SetInstanceAngularSpacing)
  Sets the InstanceAngularSpacing.
 
    [**SetRotationAxis**](#SetRotationAxis)
  Sets the rotation axis.
 
    [**SetRotationCenter**](#SetRotationCenter)
  Sets the rotation center.
 
    [**SetUnequalInstanceNumber**](#SetUnequalInstanceNumber)
  Sets the Instance Number.
 
    [**SetUnequalStep**](#SetUnequalStep)
  This method is deprecated
 Sets the UnequalStep.

 ## Properties   

 **Example:**
 The following example returns in AngularDirPos the
 position of the shape to be copied along the angular direction.


 **Example:**
 The following example returns in repartA
 the angular repartition of the
 circular pattern firstPattern:


 **Example:**
 The following example returns in parameters the circular pattern parameters
 of the firstPattern circular pattern,
 and then sets it to catCompleteCrown,
 so that only the number of instances is used to define the Pattern:


 **True** if the copied shapes are rotated.

 **Example:**
 The following example returns in alignedR
 the radial alignment of the
 circular pattern firstPattern,
 and then sets it to False:


 **Example:**
 The following example returns in RadialDirPos the
 position of the shape to be copied along the
 radial direction.


 **Example:**
 The following example returns in repartR
 the radial repartition of the
 circular pattern firstPattern:


 **True** if the shapes are copied counterclockwise
 when the rotation axis direction goes towards you when
 you look at the crown.

 **Example:**
 The following example returns in alignedAxis
 whether the circular pattern firstPattern is built
 clockwise, and then sets it to True:


 ## Methods   

 **Example:**
 The following example returns in axisArray the rotation axis
 components of the circular pattern firstPattern:


 **Example:**
 The following example returns in centerArray
 the rotation center
 coordinates of the circular pattern firstPattern,
 and saves them in variables:


   **Parameters:**

     iInstanceNumber
      The Instance Number
 
     iAngularSpacing
      The Angular Spacing

 **Example:**
 The following example sets the InstanceAngularSpacing of the circular pattern

   **Parameters:**

     iRotationAxis
      The rotation axis.
   It is passed as reference and can
   be valuated with a line, an edge or a plane reference: in this
   case the plane normal is taken into account.  

 The following 

 objects are supported:  
, 
  
 and 
. 
 
 **Example:**
 The following example sets the rotation axis of the circular pattern
 firstPattern with the refLine1 reference:


   **Parameters:**

     iRotationCenter
      The rotation center

 **Example:**
 The following example sets the rotation center of the circular pattern
 firstPattern with point1Ref point:


   **Parameters:**

     iInstanceNumber
      The Instance Number

 **Example:**
 The following example modifies the instance number for unequal angular spacing

   **Parameters:**

     iInstanceNumber
      The Instance Number

 **Example:**
 The following example creates the number of pattern spacing objects in pattern object

---
