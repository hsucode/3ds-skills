# DrawingViewGenerativeBehavior (Object)

*** Represents the generative behavior of a drawing view.***  

 The generative behavior of a drawing view is an object that defines the
 parameters used to generate the drawing view from the document it
 represents.
 Main parameters include the type of the view, the plane on which the view
 is projected, the document to represent, and additional parameters depending
 on the view type.---

 ## Property Index
 
    [**ColorInheritanceMode**](#ColorInheritanceMode)
  Returns or sets the view color inheritance mode.
 
    [**Document**](#Document)
  Returns or sets the document used to generate the drawing view.
 
    [**FilletRepresentation**](#FilletRepresentation)
  Returns or sets the view Fillet representation mode.
 
    [**HiddenLineMode**](#HiddenLineMode)
  Returns or sets the view hidden line drawing mode.
 
    [**ImageViewMode**](#ImageViewMode)
  Returns or sets the view generation mode as pixel image.
 
    [**LimitBoundingBox**](#LimitBoundingBox)
  Returns or sets the bounding box limits under which a part.
 
    [**ParentView**](#ParentView)
  Returns the parent view.
 
    [**PointsProjectionMode**](#PointsProjectionMode)
  Returns or sets projection mode for 3D points.
 
    [**PointsSymbol**](#PointsSymbol)
  Returns or sets symbol for projected points.
 
    [**RepresentationMode**](#RepresentationMode)
  Returns or sets generated geometry representation mode.

 ## Method Index
 
    [**ApplyBreakoutTo**](#ApplyBreakoutTo)
  If a view have gone through a breakout view operation, this method realize 
 a breakout view on the view given as parameter, and the other types of 
 the view remain.
 
    [**DefineAuxiliaryView**](#DefineAuxiliaryView)
  Defines an auxiliary drawing view.
 
    [**DefineBox3DView**](#DefineBox3DView)
  Defines a drawing view intersected with a 3D box.
 
    [**DefineBreakout**](#DefineBreakout)
 	Defines a breakout on the current view.
 
    [**DefineBrokenView**](#DefineBrokenView)
  Defines a broken drawing view.
 
    [**DefineCircularClippingView**](#DefineCircularClippingView)
 	Defines a Circular clipping on the current view.
 
    [**DefineCircularDetailView**](#DefineCircularDetailView)
  Defines a detail or a clipped drawing view.
 
    [**DefineCircularExactClippingView**](#DefineCircularExactClippingView)
 	Defines a Circular exact clipping on the current view.
 
    [**DefineFrontView**](#DefineFrontView)
  Defines a front drawing view.
 
    [**DefineIsometricView**](#DefineIsometricView)
  Defines an isometric drawing view.
 
    [**DefinePolygonalClippingView**](#DefinePolygonalClippingView)
 	Defines a polygonal clipping on the current view.
 
    [**DefinePolygonalDetailView**](#DefinePolygonalDetailView)
  Defines a detail or a clipped drawing view.
 
    [**DefinePolygonalExactClippingView**](#DefinePolygonalExactClippingView)
 	Defines a polygonal exact clipping on the current view.
 
    [**DefineProjectionView**](#DefineProjectionView)
  Defines a projection drawing view.
 
    [**DefineSectionView**](#DefineSectionView)
  Defines a section drawing view.
 
    [**DefineStandAloneSection**](#DefineStandAloneSection)
 	Defines a section view without a reference view.
 
    [**DefineTPSSectionView**](#DefineTPSSectionView)
  Defines a TPS section drawing view.
 
    [**DefineUnfoldedView**](#DefineUnfoldedView)
  Defines a unfolded drawing view.
 
    [**ForceUpdate**](#ForceUpdate)
  Forces the Update the drawing view even if not necessary.
 
    [**GetAxisSysteme**](#GetAxisSysteme)
  Retrieves the axis systeme associated with the view.
 
    [**GetGPSName**](#GetGPSName)
  Retrieves the set of generative parameters currently applied to the view.
 
    [**GetProjectionPlane**](#GetProjectionPlane)
  Returns the drawing view projection plane.
 
    [**GetProjectionPlaneNormal**](#GetProjectionPlaneNormal)
   Returns the normal vector of the drawing view projection plane.
 
    [**SetAxisSysteme**](#SetAxisSysteme)
  Defines an axis systeme in the view.
 
    [**SetGPSName**](#SetGPSName)
  Applies a set of generative parameters to the current view.
 
    [**SetProjectionPlane**](#SetProjectionPlane)
  Sets the drawing view projection plane.
 
    [**UnBreak**](#UnBreak)
  If a view have been broken with lines in order to hide an area of this view,
 this method undoes this modification of the view, and the other types
 of view remain.
 
    [**UnBreakout**](#UnBreakout)
  If a view have gone through a breakout view operation, this method removes 
 all the breakout view done on this view, and the other types of view remain.
 
    [**UnBreakoutNum**](#UnBreakoutNum)
  If a view have gone through a breakout view operation, this method removes 
 the specified breakout view done on this view, and the other types of view remain.
 
    [**UnClip**](#UnClip)
  If a view have been clipped, this method removes the last clipping view done
 on this view, and the other types of view remain.
 
    [**Update**](#Update)
  Updates the drawing view.

 ## Properties   

   **Returns:** 
    S_OK if the operation succeeded.
 E_FAIL For both methods, if an unspecified failure has occurred

   Example:  


   **Returns:** 
    S_OK if the operation succeeded.
 E_FAIL For both methods, if an unspecified failure has occurred

   **Returns:** 
    S_OK if the operation succeeded.
 E_FAIL For both methods, if an unspecified failure has occurred and 
 for the put_RepresentationMode method if the drawing view owns a detail, section or 
 breakout specification. 

   Example:  


 ## Methods   

   **Parameters:**

     iXStartPoint,iYStartPoint
      The coordinates of the trace line segment start point,
   expressed with respect of the parent view axis system
 
     iXEndPoint,iYEndPoint
      The coordinates of the trace line segment end point,
   expressed with respect of the parent view axis system
 
     iSideToDraw
      This side is defined according to the trace line segment.
   This segment is oriented from its start point to its end point.
   When looking along this segment, from its start point towards its
   end point, setting iSideToDraw to 0 (clockwise) draws the
   auxiliary view as if it were seen from the left of the segment
   in the parent view.
   Setting iSideToDraw to 1 (counterclockwise) draws the
   auxiliary view as if it were seen from the right of the segment.

   0 Clockwise

   1 Counterclockwise
 
     iParentViewGenerativeBehavior
      The generative behavior of the parent view in which the line segment
   representing the projection plane trace is defined

   Example:  


   **Parameters:**

     iBoxableObject
      The 3D box object which must implement the CATIASection interface

   **Parameters:**

     Profil
    			the profile used, stored as a CATSafeArrayVariant of 2D coordinates,
			of dimension 2*n, n the number of control points on profile. 
		
     Plane1
   			the first reference plane, stored as a CATSafeArrayVariant [9] :
			Plane1 [0...2] : Plane origine coordinates
			Plane1 [3...5] : First direction vector coordinates
			Plane1 [6...8] : Second direction vector coordinates.
          This plane must intersect the 3D Volume.
		
     Plane2
   			the second reference plane, stored as a CATSafeArrayVariant [9] :
			This plane2 is not used.
	Returns **Legal values **:
			S_OK if breakout definition succeeded or
			E_FAIL if the breakout definition failed

   **Parameters:**

     iBrokenLinesExtremities
      The lines defining the broken profile.
   This lines is passed as its point coordinate table. 
   Only two lines have to be defined.
   It has the following contents:
   
     iBrokenLinesExtremities[0] = X1     x coordinate of the first point for the first line
     iBrokenLinesExtremities[1] = Y1     y coordinate of the first point for the first line
     iBrokenLinesExtremities[2] = X2     x coordinate of the second point for the first line
     iBrokenLinesExtremities[3] = Y2     y coordinate of the second point for the first line
     iBrokenLinesExtremities[4] = X3     x coordinate of the first point for the second line
     iBrokenLinesExtremities[5] = Y3     y coordinate of the first point for the second line
     iBrokenLinesExtremities[6] = X4     x coordinate of the second point for the second line
     iBrokenLinesExtremities[7] = Y4     y coordinate of the second point for the second line

     iXDirection,iYDirection
      The direction stands for the translation.
   The direction must be horizontal or vertical.

   Example:  


   **Parameters:**

     XCenter,
    YCenter 			clipping circle center position. 
		
     Radius
   			clipping circle radius.
	Returns **Legal values **:
			S_OK if clipping definition succeeded or
			E_FAIL if the clipping definition failed

   **Parameters:**

     iXCenter,iYCenter
      The circle center coordinates, expressed in the parent view axis system
 
     iRadius
      The circle radius
 
     iParentViewGenerativeBehavior
      The generative behavior of the parent view in which the circular clipping
   is defined.
   For a clipped view, iParentViewGenerativeBehavior must be set to
   the current drawing view.

   Example:  


   **Parameters:**

     XCenter,
    YCenter 			clipping circle center position. 
		
     Radius
   			clipping circle radius.
	Returns **Legal values **:
			S_OK if clipping definition succeeded or
			E_FAIL if the clipping definition failed

   **Parameters:**

     iX1,iY1,iZ1
      The components of the first vector with respect to the document 3D axis
   system 
 
     iX2,iY2,iZ2
      The components of the second vector with respect to the document 3D axis
   system 

   Example:  


   **Parameters:**

     iX1,iY1,iZ1
      The components of the first vector with respect to the document 3D axis
   system 
 
     iX2,iY2,iZ2
      The components of the second vector with respect to the document 3D axis
   system 

   Example:  


   **Parameters:**

     profil
    			the profile used, stored as a CATSafeArrayVariant of 2D coordinates,
			of dimension 2*n, n the number of control points on profile. 
	Returns **Legal values **:
			S_OK if clipping definition succeeded or
			E_FAIL if the clipping definition failed

   **Parameters:**

     iProfile
      The polyline defining the detail profile.
   This polyline is passed as its point coordinate table. 
   The polyline is automatically closed. 
   It has the following contents:
   
     iProfile[0] = X1     x coordinate of the first point
     iProfile[1] = Y1     y coordinate of the first point
     iProfile[2] = X2     x coordinate of the second point
     iProfile[3] = Y2     y coordinate of the second point
     ...
     iProfile[2n-2] = Xn  x coordinate of the nth and last point
     iProfile[2n-1] = Yn  y coordinate of the nth and last point

     iParentViewGenerativeBehavior
      The generative behavior of the parent view in which the poligonal clipping
   is defined.
   For a clipped view, iParentViewGenerativeBehavior must be set to
   the current drawing view.

   Example:  


   **Parameters:**

     profil
    			the profile used, stored as a CATSafeArrayVariant of 2D coordinates,
			of dimension 2*n, n the number of control points on profile. 
	Returns **Legal values **:
			S_OK if clipping definition succeeded or
			E_FAIL if the clipping definition failed

   **Parameters:**

     iParentViewGenerativeBehavior
      The generative behavior of the parent view.
 
     iType
      The type of the drawing view with respect to its parent view

   Example:  


   **Parameters:**

     iProfile
      The polyline defining the section profile.
   This polyline is passed as its point coordinate table.
   It has the following contents:
   
     iProfile[0] = X1     x coordinate of the first point
     iProfile[1] = Y1     y coordinate of the first point
     iProfile[2] = X2     x coordinate of the second point
     iProfile[3] = Y2     y coordinate of the second point
     ...
     iProfile[2n-2] = Xn  x coordinate of the nth and last point
     iProfile[2n-1] = Yn  y coordinate of the nth and last point

     iSectionType
      The section type: SectionCut or SectionView
 
     iProfileType
      The cutting profile type: Offset or Aligned
 
     iSideToDraw
      The side of the section to draw.
   This side is defined according to the first segment of the section
   profile.
   This segment is oriented from its start point to its end point.
   When looking along this segment, from its start point towards its
   end point, setting iSideToDraw to 0 (clockwise) draws the
   section seen from the left of the segment.
   Setting iSideToDraw to 1 (counterclockwise)draws the
   section seen from the right of the segment.

   0 Clockwise

   1 Counterclockwise
 
     iParentViewGenerativeBehavior
      The generative behavior of the parent view.
   The section profile is defined with respect to this parent view axis
   system

   Example:  


   **Parameters:**

     profil
    		the profile used, stored as a CATSafeArrayVariant of 2D coordinates,
		of dimension 2*n, n the number of control points on profile.
	
     type_of_section
   		**Legal values **:
			 SectionCut 
			 SectionView 
	
     type_of_profile
   		**Legal values **:
			 Aligned 
			 Offset 
	
     iPlane
   		the reference plane, on which the profile lies 
		Plane1 [0...2] : Plane origine coordinates
		Plane1 [3...5] : First direction vector coordinates
		Plane1 [6...8] : Second direction vector coordinates.
	
     iSide
   		**Legal values **:
			 1 
			 -1 

   **Returns:** 
   		S_OK if the section was correctly defined
		E_FAIL if the operation failed.

   Example:  


   **Parameters:**

     iProfile
      The polyline defining the section profile.
   This polyline is passed as its point coordinate table.
   It has the following contents:
   
     iProfile[0] = X1     x coordinate of the first point
     iProfile[1] = Y1     y coordinate of the first point
     iProfile[2] = X2     x coordinate of the second point
     iProfile[3] = Y2     y coordinate of the second point
     ...
     iProfile[2n-2] = Xn  x coordinate of the nth and last point
     iProfile[2n-1] = Yn  y coordinate of the nth and last point

     iSectionType
      The section type: SectionCut or SectionView
 
     iProfileType
      The cutting profile type: Offset or Aligned
 
     iSideToDraw
      The side of the section to draw.
   This side is defined according to the first segment of the section
   profile.
   This segment is oriented from its start point to its end point.
   When looking along this segment, from its start point towards its
   end point, setting iSideToDraw to 0 (clockwise) draws the
   section seen from the left of the segment.
   Setting iSideToDraw to 1 (counterclockwise)draws the
   section seen from the right of the segment.

   0 Clockwise

   1 Counterclockwise
 
     iParentViewGenerativeBehavior
      The generative behavior of the parent view.
   The section profile is defined with respect to this parent view axis
   system

   Example:  


   **Parameters:**

     iX1,iY1,iZ1
      The components of the first vector with respect to the document 3D axis
   system 
 
     iX2,iY2,iZ2
      The components of the second vector with respect to the document 3D axis
   system 

   Example:  


   **Parameters:**

     oProduct
   		The reference product stored as a CATIABase.
		
     oAxisSysteme
   		The axis system stored as a CATIABase.

   **Parameters:**

     ioGPSName
   		The XML file where generative parameters are retrieved from

   **Returns:** 
    S_OK if the operation succeeded.
 E_FAIL 

   Example:  


   **Parameters:**

     oX1,oY1,oZ1
      The components of the first vector with respect to the document 3D axis
   system 
 
     oX2,oY2,oZ2
      The components of the second vector with respect to the document 3D axis
   system 

   Example:  


   **Parameters:**

     oXNormal,oYNormal,oZNormal
      The components of the projection plane normal vector with respect to the
   document 3D axis system 

   Example:  


   **Parameters:**

     iProduct
   		The reference product stored as a CATIABase.
		
     iAxisSysteme
   		The axis system stored as a CATIABase.

   **Parameters:**

     iGPSName
   		The XML file where generative parameters are retrieved from

   **Returns:** 
    S_OK if the operation succeeded.
 E_FAIL 

   Example:  


   **Parameters:**

     iX1,iY1,iZ1
      The components of the first vector with respect to the document 3D axis
   system 
 
     iX2,iY2,iZ2
      The components of the second vector with respect to the document 3D axis
   system 

   Example:  


   **Parameters:**

     iBreakoutNumber
      The reference number of the breakout view to be removed (1 to n)

   Example:  
