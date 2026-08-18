# Layout2DView (Object)

***   The interface to access a Layout2D View.***  

---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or sets the angle of the Layout2D view.
 
    [**Arrows**](#Arrows)
  Returns the drawing arrow collection of the Layout2D view.
 
    [**Components**](#Components)
  Returns the Layout2D component instances collection (i.
 
    [**Dimensions**](#Dimensions)
  Returns the drawing dimension collection of the Layout2D view.
 
    [**Factory2D**](#Factory2D)
  Returns the 2D factory of the Layout2D view.
 
    [**FrameVisualization**](#FrameVisualization)
  Returns or sets the Layout2D view frame visualization state.
 
    [**GeometricElements**](#GeometricElements)
  Returns the collection of geometric elements included in the Layout2D view sketch.
 
    [**LockStatus**](#LockStatus)
  Returns or sets the lock status of a Layout2D view.
 
    [**Pictures**](#Pictures)
  Returns the drawing picture collection of the Layout2D view.
 
    [**ReferenceView**](#ReferenceView)
  Returns or sets the reference view.
 
    [**Tables**](#Tables)
  Returns the drawing table collection of the drawing view.
 
    [**Texts**](#Texts)
  Returns the drawing text collection of the Layout2D view.
 
    [**Threads**](#Threads)
  Returns the drawing thread collection of the Layout2D view.
 
    [**ViewScale**](#ViewScale)
  Returns or sets the scale of the Layout2D view.
 
    [**Visu2DMode**](#Visu2DMode)
  Sets/Gets the 2D mode for background visualization of the view.
 
    [**VisuBackground**](#VisuBackground)
  Sets/Gets the 2D-3D background visu mode of the view
 ie in the 3D windows and in the background of each view in every 2D context.
 
    [**VisuIn3D**](#VisuIn3D)
  Sets/Gets the 3D visualization mode of the view in the 3D Viewer
 ie in the 3D windows and in the background of each view in every 2D context.
 
    [**Weldings**](#Weldings)
  Returns the drawing welding collection of the Layout2D view.
 
    [**x**](#x)
  Returns or sets the x coordinate of the Layout2D view coordinate system origin.
 
    [**y**](#y)
  Returns or sets the y coordinate of the Layout2D view coordinate system origin.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates the Layout2D view.
 
    [**AlignedWithReferenceView**](#AlignedWithReferenceView)
  Activates the alignment with the reference view.
 
    [**GetViewName**](#GetViewName)
  Returns the prefix, the ident and the suffix of the name of 
 the Layout2D view.
 
    [**SaveEdition**](#SaveEdition)
  Saves the Sketch Edition.
 
    [**SetViewName**](#SetViewName)
  Sets the prefix, the ident and the suffix of the name of 
 the Layout2D view.
 
    [**Size**](#Size)
  Returns the bounding box of the Layout2D view.
 
    [**UnAlignedWithReferenceView**](#UnAlignedWithReferenceView)
  Deactivates the alignment with the reference view.

 ## Properties   

 **Example:**
 
 This example sets the angle of the MyView Layout2D view to 90
 degrees clockwise.
 You first need to compute the angle in radians and set the
 minus sign to indicate the rotation is clockwise.


 **Example:**
 
 This example retrieves in ArrowCollection the collection of
 arrows of the MyView Layout2D view.


 **Example:**
 
 This example retrieves in ComponentCollection the collection of
 component instances of the MyView Layout2D view.


 **Example:**
 
 This example retrieves in DimensionCollection the collection of
 dimensions of the MyView Layout2D view.


 **Example:**
 The following example returns in my2DFactory the 2D factory  

 of the view myView:


 **True** if the Layout2D view frame is visible.

 **Example:**
 
 This example shows the frame of the MyView Layout2D view.


 **Example:**
 The following example returns in colGeometry the list of geometric
 elements in the view myView:


 **Example:**
 
 This example locks the ViewToWorkOn Layout2D view.


 **Example:**
 
 This example retrieves in PictureCollection the collection of
 pictures of the MyView Layout2D view.


 **Example:**
 
 This example retrieves in ReferenceView the view used as reference
 by the MyView Layout2D view.


 **Example:**
 
 This example retrieves in TextCollection the collection of
 texts of the MyView Layout2D view.


 **Example:**
 
 This example retrieves in TextCollection the collection of
 texts of the MyView Layout2D view.


 **Example:**
 
 This example retrieves in ThreadCollection the collection of
 threads of the MyView Layout2D view.


 **Example:**
 
 This example sets the scale of the MyView Layout2D view to 0.5.


   **See also:** 
   
   Example:  


   **See also:** 
   
   Example:  


   **See also:** 
   
   Example:  


 **Example:**
 
 This example retrieves in weldingCollection the collection of
 weldings of the MyView Layout2D view.


 **Example:**
 
 This example retrieves the x coordinate of the coordinate system origin of the
 MyView.


 **Example:**
 
 This example sets the y coordinate of the coordinate system origin of the
 MyView to 5 inches.
 You need first to convert the 5 inches into millimeters.


 ## Methods   

 **Example:**
 
 This example activates the ViewToWorkOn Layout2D view.


 **Example:**
 
 This example activates the alignment from the MyView
 Layout2D view to its reference view.


 **Example:**
 The following example saves the edition of the Layout2D view MyView:


   **Parameters:**

     oValues
      The values of the view bounding box: Xmin, Xmax, Ymin, Ymax

   Example:  


 **Example:**
 
 This example deactivates the alignment from the MyView
 Layout2D view to its reference view.


---
