# SfmFactory (Object)

*** Interface to create Structure Functional Modeler Objects.***  

 **Role**: To create the structure object such as SuperPlate, Stiffener, StiffenerOnFreeEdge, Beam, Opening and Connection.---

 ## Method Index
 
    [**AddAdvSuperPlate**](#AddAdvSuperPlate)
  Creates an advanced SuperPlate.
 
    [**AddMemberBeamsAndPlane**](#AddMemberBeamsAndPlane)
  Creates a Member between two existing members using Plane.
 
    [**AddMemberCrv**](#AddMemberCrv)
  Creates a SuperMember on a curve.
 
    [**AddMemberCrvOnRef**](#AddMemberCrvOnRef)
  Creates a SuperMember on a curve and on a reference surface.
 
    [**AddMemberPtLength**](#AddMemberPtLength)
  Creates a straight SuperMember defined by a point, a direction and a length.
 
    [**AddMemberPtOnCrvPt**](#AddMemberPtOnCrvPt)
  Creates a straight SuperMember between a point on curve and a point.
 
    [**AddMemberPtOnCrvPtOnCrv**](#AddMemberPtOnCrvPtOnCrv)
  Creates a straight SuperMember between two points on curve.
 
    [**AddMemberPtPt**](#AddMemberPtPt)
  Creates a straight SuperMember between two points.
 
    [**AddMemberPtPtOnCrv**](#AddMemberPtPtOnCrv)
  Creates a straight SuperMember between a point and a point on curve.
 
    [**AddMemberPtUpToLimit**](#AddMemberPtUpToLimit)
  Creates a straight member defined by a point, a direction and a limit.
 
    [**AddMemberSurfSurf**](#AddMemberSurfSurf)
  Creates a SuperMember by the intersection of two surfaces.
 
    [**AddSuperPlate**](#AddSuperPlate)
  Creates a SuperPlate.
 
    [**AddSuperStiffener**](#AddSuperStiffener)
  Creates a SuperStiffener.
 
    [**AddSuperStiffenerOnFreeEdge**](#AddSuperStiffenerOnFreeEdge)
  Creates a SuperStiffener on Free Edge.
 
    [**GetManager**](#GetManager)
  Retrieved the services manager.

 ## Methods   

   **Parameters:**

     iCategory
    [in]   Category.
 
     iSupport
    [in]   Support surface.
 
     iDestination
    [in]   SuperPlate's destination.
 
     oSuperPlate
    [out]   SuperPlate.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iMember1
    [in]   First Member.
 
     iMember1
    [in]   Second Member.
 
     iRefPlane
    [in]   Plane
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 
   CATIASfmMemberPlane2Members

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iCurve
    [in]   Curve.
   
Sub-element(s) supported (see 

 object):  
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.
 
   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iCurve
    [in]   Curve.
   
Sub-element(s) supported (see 

 object):  
     iReference
    [in]   Surface on which the curve must lay down.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.
 
   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iPoint
    [in]   Point.
 
     iDirection
    [in]   Direction element: it can be a line or a plane.
 
     iLength
    [in]   Length.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iCurve1
    [in]   Curve.
 
     iRatioMode1
    [in]   If true then Ratio, if false then Length mode for the point on curve.
 
     iOffset1
    [in]   Offset.
 
     iPoint2
    [in]   Point.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iCurve1
    [in]   Curve.
 
     iRatioMode1
    [in]   If true then Ratio, if false then Length mode for the point on curve.
 
     iOffset1
    [in]   Offset.
 
     iCurve2
    [in]   Curve.
 
     iRatioMode2
    [in]   If true then Ratio, if false then Length mode for the point on curve.
 
     iOffset2
    [in]   Offset.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iPoint1
    [in]   Point.
 
     iPoint2
    [in]   Point.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iPoint1
    [in]   Point.
 
     iCurve2
    [in]   Curve.
 
     iRatioMode2
    [in]   If true then Ratio, if false then Length mode for the point on curve.
 
     iOffset2
    [in]   Offset.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iPoint
    [in]   Point.
 
     iDirection
    [in]   Direction element: it can be a line or a plane.
 
     iLimit
    [in]   Limit: it can be any kind of geometric element.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Member's category.
 
     iSectionName
    [in]   Name of the section.
 
     iSurface1
    [in]   First surface.
 
     iSurface2
    [in]   Second surface.
 
     iDestination
    [in]   Member's destination.
 
     oMember
    [out]   Member.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Category.
 
     iSupport
    [in]   Support surface.
 
     iDestination
    [in]   SuperPlate's destination.
 
     oSuperPlate
    [out]   SuperPlate.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Category.
 
     iSectionName
    [in]   Section name.
 
     iSuperPlate
    [in]   SuperPlate to be stiffened.
 
     oSuperStiffener
    [out]   SuperStiffener.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Parameters:**

     iCategory
    [in]   Category.
 
     iSectionName
    [in]   Section name.
 
     iSuperPlate
    [in]   SuperPlate to be stiffened.
 
     iFreeEdge
    [in]   Support to be used for creating SFE.
 
     oSuperStiffenerOnFreeEdge
    [out]   SuperStiffener on free edge.

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

   **Returns:** 
      `S_OK` if everything ran ok.
 
   **See also:** 

---
