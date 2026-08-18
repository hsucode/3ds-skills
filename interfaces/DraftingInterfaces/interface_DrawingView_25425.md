# DrawingView (Object)

***  Represents a drawing view in a drawing sheet.***  

 The drawing view is included in a drawing sheet and contains
   texts,leaders, dimensions, arrows, pictures, tables, 2D Geometry and 2D component.
 **Warning**: This interface is not available with 2D Layout for 3D Design.---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or sets the angle of the drawing view.
 
    [**Arrows**](#Arrows)
  Returns the drawing arrow collection of the drawing view.
 
    [**Components**](#Components)
  Returns the drawing component instances collection (i.
 
    [**Dimensions**](#Dimensions)
  Returns the drawing dimension collection of the drawing view.
 
    [**Factory2D**](#Factory2D)
  Returns the 2D factory of the drawing view.
 
    [**FrameVisualization**](#FrameVisualization)
  Returns or sets the drawing view frame visualization state.
 
    [**GenerativeBehavior**](#GenerativeBehavior)
  Returns the generative behavior of the drawing view.
 
    [**GenerativeLinks**](#GenerativeLinks)
  Returns the generative links of the drawing view.
 
    [**GeometricElements**](#GeometricElements)
  Returns the collection of geometric elements included in the drawing view sketch.
 
    [**LockStatus**](#LockStatus)
  Returns or sets the lock status of a drawing view.
 
    [**Pictures**](#Pictures)
  Returns the drawing picture collection of the drawing view.
 
    [**ReferenceView**](#ReferenceView)
  Returns or sets the reference view.
 
    [**Scale**](#Scale)
  Returns or sets the scale of the drawing view.
 
    [**Scale2**](#Scale2)
  Returns or sets the scale of the drawing view (Workaround for VBA keyword).
 
    [**Tables**](#Tables)
  Returns the drawing table collection of the drawing view.
 
    [**Texts**](#Texts)
  Returns the drawing text collection of the drawing view.
 
    [**Threads**](#Threads)
  Returns the drawing thread collection of the drawing view.
 
    [**ViewType**](#ViewType)
  Returns the drawing view type.
 
    [**Weldings**](#Weldings)
  Returns the drawing welding collection of the drawing view.
 
    [**x**](#x)
  For an interactive view, get_x and put_x methods are equivalents to get_xAxisData, put_xAxisData 
 In a generative case, get_x.
 
    [**xAxisData**](#xAxisData)
  Returns or sets the x coordinate of the drawing view coordinate system origin.
 
    [**y**](#y)
  For an interactive view, get_y and put_y methods are equivalents to get_yAxisData, put_yAxisData 
 In a generative case, get_y.
 
    [**yAxisData**](#yAxisData)
  Returns or sets the y coordinate of the drawing view coordinate system origin.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates the drawing view.
 
    [**AlignedWithReferenceView**](#AlignedWithReferenceView)
  Activates the alignment with the reference view.
 
    [**GetViewName**](#GetViewName)
  Returns the prefix, the ident and the suffix of the name of 
 the drawing view.
 
    [**InsertViewAngle**](#InsertViewAngle)
  Insert the Angle parameter in the text of the drawing text.
 
    [**InsertViewScale**](#InsertViewScale)
  Insert the scale parameter in the text of the drawing text.
 
    [**IsGenerative**](#IsGenerative)
  Returns whether the drawing view has a generative behavior.
 
    [**Isolate**](#Isolate)
  Isolates the drawing view.
 
    [**SaveEdition**](#SaveEdition)
  Saves the Sketch Edition.
 
    [**SetViewName**](#SetViewName)
  Sets the prefix, the ident and the suffix of the name of 
 the drawing view.
 
    [**Size**](#Size)
  Returns the bounding box of the drawing view.
 
    [**UnAlignedWithReferenceView**](#UnAlignedWithReferenceView)
  Deactivates the alignment with the reference view.

 ## Properties   

 **Example:**
 
 This example sets the angle of the MyView drawing view to 90
 degrees clockwise.
 You first need to compute the angle in radians and set the
 minus sign to indicate the rotation is clockwise.


 **Example:**
 
 This example retrieves in ArrowCollection the collection of
 arrows of the MyView drawing view.


 **Example:**
 
 This example retrieves in ComponentCollection the collection of
 component instances of the MyView drawing view.


 **Example:**
 
 This example retrieves in DimensionCollection the collection of
 dimensions of the MyView drawing view.


 **Example:**
 The following example returns in my2DFactory the 2D factory  

 of the view myView:


 **True** if the drawing view frame is visible.
 **Warning**: This method is not available with 2D Layout for 3D Design.

 **Example:**
 
 This example shows the frame of the MyView drawing view.


 **Example:**
 
 This example retrieves in MyViewGenBehavior the generative behavior
 of the MyView drawing view.


 **Example:**
 
 This example retrieves in MyViewGenLinks the generative links
 of the MyView drawing view.


 **Example:**
 The following example returns in colGeometry the list of geometric
 elements in the view myView:


 **Example:**
 
 This example locks the ViewToWorkOn drawing view.


 **Example:**
 
 This example retrieves in PictureCollection the collection of
 pictures of the MyView drawing view.


 **Warning**: This method is not available with 2D Layout for 3D Design.

 **Example:**
 
 This example retrieves in ReferenceView the view used as reference
 by the MyView drawing view.


 **Example:**
 
 This example sets the scale of the MyView drawing view to 0.5.


 **Example:**
 
 This example sets the scale of the MyView drawing view to 0.5.


 **Example:**
 
 This example retrieves in TextCollection the collection of
 texts of the MyView drawing view.


 **Example:**
 
 This example retrieves in TextCollection the collection of
 texts of the MyView drawing view.


 **Example:**
 
 This example retrieves in ThreadCollection the collection of
 threads of the MyView drawing view.


 **Example:**
 
 This example retrieves in weldingCollection the collection of
 weldings of the MyView drawing view.


 **Example:**
 
 This example retrieves the x coordinate of the view relative position
 MyView.


 **Example:**
 
 This example retrieves the x coordinate of the coordinate system origin of the
 MyView drawing view.


 **Example:**
 
 This example sets the y coordinate of the view relative position
 MyView to 5 inches.
 You need first to convert the 5 inches into millimeters.


 **Example:**
 
 This example sets the y coordinate of the coordinate system origin of the
 MyView drawing view to 5 inches.
 You need first to convert the 5 inches into millimeters.


 ## Methods   

 **Example:**
 
 This example activates the ViewToWorkOn drawing view.


 **Example:**
 
 This example activates the alignment from the MyView
 drawing view to its reference view.


   **Parameters:**

     iFirst
      The first character from which the parameter is inserted 
 
     ioText
      The text on wich the scale parameter will be inserted
 
 **Example:**
 
 This example insert the Angle parameter of MyView drawing view
 at the end of MyText drawing text.


   **Parameters:**

     iFirst
      The first character from which the parameter is inserted 
 
     ioText
      The text on wich the scale parameter will be inserted
 
 **Example:**
 
 This example insert the Scale parameter of MyView drawing view
 at the first character of MyText drawing text.


 **True** if the drawing view has a generative behavior.

 **Example:**
 
 This example retrieves in GenView if the
 MyView drawing view has a generative behavior property set.


 **Example:**
 
 This example isolates the MyView drawing view.


 **Example:**
 The following example saves the edition of the drawing view MyView:


   **Parameters:**

     oValues
      The values of the view bounding box: Xmin, Xmax, Ymin, Ymax

   Example:  


 **Example:**
 
 This example deactivates the alignment from the MyView
 drawing view to its reference view.


---
