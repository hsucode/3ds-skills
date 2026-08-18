# Stiffener (Object)

*** Represents the stiffener shape.***  

 A stiffener is made up of a sketch used as the stiffener profile,
 that is extruded (offset) and that fills the nearest shape.
 This is a "positive" shape: it adds material to the body it
 belongs to.---

 ## Property Index
 
    [**IsFromTop**](#IsFromTop)
  Returns or sets whether the stiffener is From Side or From Top.
 
    [**IsSymmetric**](#IsSymmetric)
  Returns or sets whether the stiffener is symmetric.
 
    [**Thickness**](#Thickness)
  Returns the stiffener thickness.
 
    [**ThicknessFromTop**](#ThicknessFromTop)
  Returns the stiffener thickness top in case of From Top stiffener.

 ## Method Index
 
    [**ReverseDepth**](#ReverseDepth)
  Reverses the stiffener direction.
 
    [**ReverseThickness**](#ReverseThickness)
  Reverses the stiffener thickness direction.

 ## Properties   

 **True** if the stiffener is From Top stiffener with respect to
 the base sketch.
 **False** if the stiffener is From Side stiffener with respect to
 the base sketch.

 **Example:**
 The following example returns in FromTopFlag
 whether the firstStiffener stiffener is From Top,
 and then sets it as From Top stiffener with respect to its base sketch:


 **True** if the stiffener is symmetric with respect to
 the base sketch.

 **Example:**
 The following example returns in symFlag
 whether the firstStiffener stiffener is symmetric,
 and then sets it as symmetric with respect to its base sketch:


 **Example:**
 The following example returns in thickness the thickness
 of the firstStiffener stiffener:


 **Example:**
 The following example returns in thicknessfromtop the thickness
 of the firstStiffener stiffener:


 ## Methods   

 **Example:**
 The following example reverses the current direction of
 the firstStiffener stiffener:


 **Example:**
 The following example reverses the current direction of
 the firstStiffener stiffener:


---
