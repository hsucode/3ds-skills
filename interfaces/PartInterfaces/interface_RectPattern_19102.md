# RectPattern (Object)

*** Represents the rectangular pattern.***  

 The shape is copied along two directions.
 Two linear repartitions control the shape copy.
 
   **See also:** 

---

 ## Property Index
 
    [**FirstDirectionRepartition**](#FirstDirectionRepartition)
  Returns the linear repartition along the first direction.
 
    [**FirstDirectionRow**](#FirstDirectionRow)
  Returns the position of the shape to be copied along the
 first linear direction.
 
    [**FirstOrientation**](#FirstOrientation)
  Returns or sets whether the pattern is built towards
 the first direction orientation.
 
    [**FirstRectangularPatternParameters**](#FirstRectangularPatternParameters)
  Returns or sets the rectangular pattern parameters required to define the pattern.
 
    [**SecondDirectionRepartition**](#SecondDirectionRepartition)
  Returns the linear repartition along the second direction.
 
    [**SecondDirectionRow**](#SecondDirectionRow)
  Returns the position of the shape to be copied along the
 second linear direction.
 
    [**SecondOrientation**](#SecondOrientation)
  Returns or sets whether the pattern is built towards
 the second direction orientation.
 
    [**SecondRectangularPatternParameters**](#SecondRectangularPatternParameters)
  Returns or sets the rectangular pattern parameters required to define the pattern.

 ## Method Index
 
    [**GetFirstDirection**](#GetFirstDirection)
  Returns the first repartition direction.
 
    [**GetSecondDirection**](#GetSecondDirection)
  Returns the second repartition direction.
 
    [**SetFirstDirection**](#SetFirstDirection)
  Sets the first repartition direction.
 
    [**SetInstanceSpacing**](#SetInstanceSpacing)
  Sets the InstanceSpacing.
 
    [**SetSecondDirection**](#SetSecondDirection)
  Sets the second repartition direction.
 
    [**SetUnequalInstanceNumber**](#SetUnequalInstanceNumber)
  Sets the Instance Number.

 ## Properties   

 **Example:**
 The following example returns in repart1
 the first linear repartition of the
 rectangular pattern firstPattern:


 **Example:**
 The following example returns in FirstDirPos the 
 position of the shape to be copied along the
 first linear direction
 in the rectangular pattern firstPattern:


 **True** if the pattern is built towards
 the first direction orientation.

 **Example:**
 The following example returns in aligned1 whether the
 rectangular pattern firstPattern is built towards the
 first direction orientation, and then sets its to True:


 **Example:**
 The following example returns in parameters the rectangular pattern parameters
 of the firstPattern rectangular pattern,
 and then sets it to catUnequalSpacing,
 so that the unqual spacing will be defined in first direction:


 **Example:**
 The following example returns in repart2
 the second linear repartition of the
 rectangular pattern firstPattern:


 **Example:**
 The following example returns in SecondDirPos the 
 position of the shape to be copied along the
 second linear direction
 in the rectangular pattern firstPattern:


 **True** if the pattern is built towards
 the second direction orientation.

 **Example:**
 The following example returns in aligned2 whether the
 rectangular pattern firstPattern is built towards the
 second direction orientation, and then sets its to False,
 meaning the pattern is built in the opposite direction:


 **Example:**
 The following example returns in parameters the rectangular pattern parameters
 of the secondPattern rectangular pattern,
 and then sets it to catUnequalSpacing,
 so that the unqual spacing will be defined in second direction:


 ## Methods   

 **Example:**
 The following example returns in FirstDir
 the first repartition direction vector
 components of the rectangular pattern firstPattern
 and saves them in variables:


 **Example:**
 The following example returns in SecondDir
 the second repartition direction vector
 components of the rectangular pattern firstPattern
 and saves them in variables:


   **Parameters:**

     iFirstDirection
      The first repartition direction.
   It is passed as a 

 and can be valuated   with a reference to a line or an edge.  

 The following 
 objects are supported:  
, 
 and 
. 
 
 **Example:**
 The following example sets the first repartition direction
 of the rectangular pattern
 firstPattern with the refToLine1 reference :


   **Parameters:**

     iInstanceNumber
      The Instance Number
 
     iSpacing
      The Spacing 
 
     iDirection
      The Instance direction

 **Example:**
 The following example sets the InstanceSpacing in a direction for unequal spacing

   **Parameters:**

     iSecondDirection
      The second repartition direction.
   It is passed as a 

 and can be valuated   with a reference to a line or an edge.  

 The following 
 objects are supported:  
, 
 and 
. 
 
 **Example:**
 The following example sets the second repartition direction
 of the rectangular pattern
 firstPattern with the refToLine2 reference :


   **Parameters:**

     iInstanceNumber
      The Instance Number
 
     iDirection
      The Instance direction

 **Example:**
 The following example modifies the instance number for unequal spacing

---
