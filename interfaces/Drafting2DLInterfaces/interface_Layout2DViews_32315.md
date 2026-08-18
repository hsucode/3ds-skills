# Layout2DViews (Object)

*** ***  

---

 ## Property Index
 
    [**ActiveView**](#ActiveView)
  Returns the active Layout2D view of the active Layout2D sheet.

 ## Method Index
 
    [**AddAuxiliary**](#AddAuxiliary)
  Creates a section or section-cut or auxiliary View2DL from a given Layout View2DL.
 
    [**AddDetail**](#AddDetail)
  Creates a detail view and adds it to the layout view collection.
 
    [**AddFrom3DPlane**](#AddFrom3DPlane)
  Creates a viewFrom3D View2DL with the given 3Dplane as its
 view plane at the given position in the given Sheet2DL.
 
    [**AddPrimary**](#AddPrimary)
  Creates a Layout view and adds it to the Layout view collection.
 
    [**AddRelated**](#AddRelated)
  Creates a projection or isometric Layout View2DL from a given View2DL.
 
    [**Item**](#Item)
  Returns a Layout2D view using its index or its name from the Layout2DViews collection.
 
    [**Remove**](#Remove)
  Removes a layout2D view from the Layout2DViews collection.

 ## Properties   

 **Example:**
 
 The following example retrieves in ViewToWorkIn
 the active Layout2D view in the Layout2DSheets collection of the layoutRoot


 ## Methods   

   **Parameters:**

     iReferenceView
    [in] The reference view. Must be a projection View.
 
     iBCSegment
    [in]  The callout's segment gives the trace of the auxiliary View2DL's projection
 plane in the reference View2DL.
 It has the following contents:
   
     iBCSegment[0] = X1     x coordinate of the first point
     iBCSegment[1] = Y1     y coordinate of the first point
     iBCSegment[2] = X2     x coordinate of the second point
     iBCSegment[3] = Y2     y coordinate of the second point

     iBCOrient
    [in]  The callout's orientation gives the direction taken into account when Layout2D
 the auxilliary View2DL.
 
     iXorient
    [in]  
     iYorient
    [in]  This point determine the type taken into account when Layout2D the auxilliary View2DL.
 
     iSectionType
     
     iX
    [in]  
     iY
    [in]  The coordinate in the Sheet2DL for the new View2DL.

   **Returns:** 
    The created Layout2D view 
 
 **Example:**
 
 The following example creates a Layout2D view named from the active view
 and retrieved in MyView
 in the Layout2D view collection of the MySheet Layout2D sheet.
 This sheet belongs to the Layout2D sheet collection of the layoutRoot


   **Parameters:**

     iDetailName
      The name to assign to the created layout view

   **Returns:** 
    The created layout view
 
   Example:  

 
 Dim MyView As Layout2DView
 Set MyView = CATIA.ActiveDocument.Part.GetItem("CATLayoutRoot").Sheets.ActiveSheet.
                      Views.AddDetail()

   **Parameters:**

     iPlane
    [in] Define the plane on wich the view as to be created
 It has the following contents:
   
     iPlane[0] = X      x coordinate of plane origin in 3D space
     iPlane[1] = Y      y coordinate of plane origin in 3D space
     iPlane[2] = Z      z coordinate of plane origin in 3D space
     iPlane[3] = H1     Define the direction which the view's viewplane H 
     iPlane[4] = H2     axis has to be colinear with
     iPlane[5] = H3       
     iPlane[6] = V1     Define the direction which the view's viewplane V
     iPlane[7] = V2     axis has to be colinear with
     iPlane[8] = V3     
   
 ** Precondition** : 1/iViewType must be either auxiliary or section or section cut.
 ** Precondition** : 2/ iFirstDirection and iSecondDirection must be orthogonal.
 
     iViewType
      The view type: catAuxiliary or catSectionCut or catSectionView
 
     iX
    [in] 
     iY
    [in] The coordinate of the new View2DL in the Sheet2DL

   **Returns:** 
    The created Layout2D view

   **Parameters:**

     iX
    [in]  
     iY
    [in]  The coordinate in the Sheet2DL for the new View2DL.

   **Returns:** 
    The created Layout2D view 
 
 **Example:**
 
 The following example creates a Layout2D view and retrieved in MyView
 in the Layout2D view collection of the Layout2D sheet.
 This sheet belongs to the Layout2D sheet collection.


   **Parameters:**

     iReferenceView
    [in]   The reference View2DL from which the new View2DL is created.
 
     iSide
    [in]   Used with the ViewBox and iReferenceView to give the related view to create (type etc).
 
     iX
    [in]  
     iY
    [in]  The coordinate in the Sheet2DL for the new View2DL.

   **Returns:** 
    The created Layout2D view ** Precondition** : The reference View2DL must be in this collection 

 **Example:**
 
 The following example creates a Layout2D view named from the active view
 and retrieved in MyView
 in the Layout2D view collection of the MySheet Layout2D sheet.
 This sheet belongs to the Layout2D sheet collection of the layoutRoot.


   **Parameters:**

     iIndex
      The index or the name of the Layout2D view to retrieve from
   the collection of Layout2D views.
   As a numerics, this index is the rank of the Layout2D view
   in the collection.
   The index of the first Layout2D view in the collection is 1, and
   the index of the last Layout2D view is Count.
   As a string, it is the name you assigned to the Layout2D view using
   the 

 property or when creating it using   the 
 method. 
   **Returns:** 
    The retrieved Layout2D view 
   Example:  


   **Parameters:**

     iIndex
      The index or the name of the Layout2D view to remove from
   the collection of Layout2D views.
   As a numerics, this index is the rank of the Layout2D view
   in the collection.
   The index of the first Layout2D view in the collection is 1, and
   the index of the last Layout2D view is Count.
   As a string, it is the name you assigned to the Layout2D view using
   the 

 property or when creating it using   the 
 method. 
 
 **Example:**
 
 The following example removes the third Layout2D view and the Layout2D view
 named TopView in the Layout2D view collection of the active sheet of a layoutRoot
 of a part of the active document, supposed to be a part document.


---
