# Section (Object)

***   Represents the Section object.***  

 The Section object is a specification of a sectioning display and computationwith a
 section plane, section slice or section box.---

 ## Property Index
 
    [**AnnotatedViews**](#AnnotatedViews)
  Returns the AnnotatedViews collection of the section.
 
    [**Behavior**](#Behavior)
  Returns or sets the general behavior of the section: 
 Freeze, Automatic update, manual update
 The behavior value are defined in 
 
    [**CutMode**](#CutMode)
  Returns or sets the cutting mode of the section.
 
    [**Group**](#Group)
  Returns or sets the sectionned group.
 
    [**Height**](#Height)
  Returns or sets the height of the section.
 
    [**Marker3Ds**](#Marker3Ds)
  Returns the Marker3Ds collection of the section.
 
    [**Thickness**](#Thickness)
  Returns or sets the thickness of the section.
 
    [**Type**](#Type)
  Returns or sets the type of the section.
 
    [**Width**](#Width)
  Returns or sets the width of the section.

 ## Method Index
 
    [**Export**](#Export)
  Exports the sections curves of the section in a document.
 
    [**GetPosition**](#GetPosition)
  Retrieves the position of the section.
 
    [**IsEmpty**](#IsEmpty)
  Indicates whether the section is empty.
 
    [**SetPosition**](#SetPosition)
  Sets the position of the section.

 ## Properties   

 ## Methods   

   **Returns:** 
       The document
 
   Example:  


   **Parameters:**

     oComponents
       The position of the section
    
    oComponents( 0) is the X component of the X-axis
    oComponents( 1) is the Y component of the X-axis
    oComponents( 2) is the Z component of the X-axis
    oComponents( 3) is the X component of the Y-axis
    oComponents( 4) is the Y component of the Y-axis
    oComponents( 5) is the Z component of the Y-axis
    oComponents( 6) is the X component of the Z-axis
    oComponents( 7) is the Y component of the Z-axis
    oComponents( 8) is the Z component of the Z-axis
    oComponents( 9) is the X component of the origin
    oComponents(10) is the Y component of the origin
    oComponents(11) is the Z component of the origin

   Example:  


   **Parameters:**

     oComponents
       The position of the section with respect to the absolute coordinate system
    
    iComponents( 0) is the X component of the X-axis
    iComponents( 1) is the Y component of the X-axis
    iComponents( 2) is the Z component of the X-axis
    iComponents( 3) is the X component of the Y-axis
    iComponents( 4) is the Y component of the Y-axis
    iComponents( 5) is the Z component of the Y-axis
    iComponents( 6) is the X component of the Z-axis
    iComponents( 7) is the Y component of the Z-axis
    iComponents( 8) is the Z component of the Z-axis
    iComponents( 9) is the X component of the origin
    iComponents(10) is the Y component of the origin
    iComponents(11) is the Z component of the origin

   Example:  


---
