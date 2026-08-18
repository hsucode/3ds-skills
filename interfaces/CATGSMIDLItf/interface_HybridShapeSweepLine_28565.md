# HybridShapeSweepLine (Object)

*** Represents the sweep line object.***  

---

 ## Property Index
 
    [**AngleLaw**](#AngleLaw)
  Returns or sets the angular law.
 
    [**AngleLawInversion**](#AngleLawInversion)
  Returns or sets whether the angular law has to be inverted.
 
    [**AngleLawType**](#AngleLawType)
  Returns or sets the angular law type.
 
    [**CanonicalDetection**](#CanonicalDetection)
  Returns or sets whether canonical surfaces of the swept surface are detected.
 
    [**Context**](#Context)
  Returns or sets the context on Sweep feature.
 
    [**DraftComputationMode**](#DraftComputationMode)
  Returns or sets the draft computation mode.
 
    [**DraftDirection**](#DraftDirection)
  Returns or sets the draft direction.
 
    [**FirstGuideCrv**](#FirstGuideCrv)
  Returns or sets the sweep operation first guide curve.
 
    [**FirstGuideSurf**](#FirstGuideSurf)
  Returns or sets the sweep operation first guide surface.
 
    [**FirstLengthLaw**](#FirstLengthLaw)
  Returns or sets the first length law useful in some linear sweep types.
 
    [**FirstLengthLawInversion**](#FirstLengthLawInversion)
  Returns or sets whether the first length law has to be inverted.
 
    [**GuideDeviation**](#GuideDeviation)
  Returns the deviation value (length) from guide curves allowed during a sweeping operation in order to smooth it.
 
    [**GuideDeviationActivity**](#GuideDeviationActivity)
  Returns or sets whether a deviation from guide curves is allowed.
 
    [**Mode**](#Mode)
  Returns or sets the linear sweep mode.
 
    [**SecondGuideCrv**](#SecondGuideCrv)
  Returns or sets the sweep operation second guide curve.
 
    [**SecondGuideSurf**](#SecondGuideSurf)
  Returns or sets the sweep operation second guide surface.
 
    [**SecondLengthLaw**](#SecondLengthLaw)
  Returns or sets second length law useful in some linear sweep types.
 
    [**SecondLengthLawInversion**](#SecondLengthLawInversion)
  Returns or sets whether the second length law has to be inverted.
 
    [**SecondTrimOption**](#SecondTrimOption)
  Returns or sets the trim option for the second tangency surface.
 
    [**SmoothActivity**](#SmoothActivity)
  Returns whether the sweeping operation is smoothed.
 
    [**SmoothAngleThreshold**](#SmoothAngleThreshold)
  Returns the angular threshold.
 
    [**SolutionNo**](#SolutionNo)
  Returns or sets the choice number, which corresponds to each solution
 of a given linear sweep case.
 
    [**Spine**](#Spine)
  Returns or sets the sweep operation spine (optional).
 
    [**TrimOption**](#TrimOption)
  Returns or sets the trim option.

 ## Method Index
 
    [**AddDraftAngleDefinitionLocation**](#AddDraftAngleDefinitionLocation)
  Adds a draft angle location.
 
    [**GetAngle**](#GetAngle)
  Returns the angle values useful in some linear sweep types.
 
    [**GetAngularLaw**](#GetAngularLaw)
  Retrieves the angular law useful in some linear sweep types.
 
    [**GetChoiceNbSurfaces**](#GetChoiceNbSurfaces)
  Gets a sequence which identifies a solution amongst all possibilities
 of a line-profile swept surface, case CATGSMLinearSweep_TwoTangencySurfaces.
 
    [**GetChoiceNo**](#GetChoiceNo)
  Retrieves the choice number associated with each solution
 of a given linear sweep case.
 
    [**GetDraftAngleDefinitionLocation**](#GetDraftAngleDefinitionLocation)
  Retrieves the draft angle location element.
 
    [**GetDraftAngleDefinitionLocationsNb**](#GetDraftAngleDefinitionLocationsNb)
  Retrieves the draft angle location list size.
 
    [**GetFirstLengthDefinitionType**](#GetFirstLengthDefinitionType)
  Retrieves the first length definition type.
 
    [**GetFirstLengthLaw**](#GetFirstLengthLaw)
  Retrieves the first length law useful in some linear sweep types.
 
    [**GetLength**](#GetLength)
  Returns the length values useful in some linear sweep types.
 
    [**GetLengthLawTypes**](#GetLengthLawTypes)
  Gets length law types.
 
    [**GetLongitudinalRelimiters**](#GetLongitudinalRelimiters)

    [**GetNbAngle**](#GetNbAngle)
  Retrieves the number of angles.
 
    [**GetNbGuideCrv**](#GetNbGuideCrv)
  Retrieves the number of guides curves.
 
    [**GetNbGuideSur**](#GetNbGuideSur)
  Retrieves the number of guide surfaces.
 
    [**GetNbLength**](#GetNbLength)
  Retrieves the number of lengths.
 
    [**GetRelimiters**](#GetRelimiters)
  Retrieves the elements relimiting the spine (or the default spine).
 
    [**GetSecondLengthDefinitionType**](#GetSecondLengthDefinitionType)
  Retrieves the second length definition type.
 
    [**GetSecondLengthLaw**](#GetSecondLengthLaw)
  Retrieves the second length law useful in some linear sweep types.
 
    [**InsertDraftAngleDefinitionLocation**](#InsertDraftAngleDefinitionLocation)
  Inserts a geometrical element and a value necessary for draft angle definition
 after a given position in the lists.
 
    [**RemoveAllDraftAngleDefinitionLocations**](#RemoveAllDraftAngleDefinitionLocations)
  Removes all geometrical elements and values necessary for draft angle definition.
 
    [**RemoveAngle**](#RemoveAngle)
  Removes an angle.
 
    [**RemoveDraftAngleDefinitionLocationPosition**](#RemoveDraftAngleDefinitionLocationPosition)
  Removes a draft angle location.
 
    [**RemoveGuideCrv**](#RemoveGuideCrv)
  Removes a guide curve.
 
    [**RemoveGuideSur**](#RemoveGuideSur)
  Removes a guide surface.
 
    [**RemoveLength**](#RemoveLength)
  Removes a length.
 
    [**SetAngle**](#SetAngle)
  Sets the angle values useful in some linear sweep types.
 
    [**SetAngularLaw**](#SetAngularLaw)
  Sets the angular law useful in some linear sweep types.
 
    [**SetChoiceNbSurfaces**](#SetChoiceNbSurfaces)
  Sets a sequence which identifies a solution amongst all possibilities
 of a line-profile swept surface, case CATGSMLinearSweep_TwoTangencySurfaces.
 
    [**SetChoiceNo**](#SetChoiceNo)
  Sets the choice number associated with each solution
 of a given linear sweep case.
 
    [**SetFirstLengthDefinitionType**](#SetFirstLengthDefinitionType)
  Sets the first length definition type.
 
    [**SetFirstLengthLaw**](#SetFirstLengthLaw)
  Sets the first length law useful in some linear sweep types.
 
    [**SetGuideDeviation**](#SetGuideDeviation)
  Sets the deviation value (length) from guide curves allowed during sweeping
 operation in order to smooth it.
 
    [**SetLength**](#SetLength)
  Sets the linear values useful in some linear sweep types.
 
    [**SetLengthLawTypes**](#SetLengthLawTypes)
  Sets length law types.
 
    [**SetLongitudinalRelimiters**](#SetLongitudinalRelimiters)

    [**SetRelimiters**](#SetRelimiters)
 	 Sets the elements relimiting the spine (or the default spine).
 
    [**SetSecondLengthDefinitionType**](#SetSecondLengthDefinitionType)
  Sets the second length definition type.
 
    [**SetSecondLengthLaw**](#SetSecondLengthLaw)
  Sets the second length law useful in some linear sweep types.
 
    [**SetSmoothAngleThreshold**](#SetSmoothAngleThreshold)
  Sets the angular threshold.

 ## Properties   

 **Example**:
 
 This example retrieves in `oContext` the context
 for the `Sweep` hybrid shape feature.


 ## Methods   

   **Parameters:**

     ipIALocElem
     The geometric element where the draft angle applies
 
     iAng
     The draft angle

   **Parameters:**

     iI
       The angle value index

   **Returns:** 
       The angle value

   **Parameters:**

     opStartAng
      The angular law start value
 
     opEndAng
      The angular law end value
 
     oLawType
      The angular law type
   
Legal angular law type values are: 
 
   **Parameters:**

     oSurfOri1
         This orientation determines the location of the results with regard to
      the first surface. Possible values are:   

      * +1 : the result is in the semi-space defined by the normal to the surface,   

      * -1 : the result is in the semi-space defined by the opposite to the normal to the surface,   

      * 0  : no orientation is specified, all the results are output,   

      * 2  : the result changes of semi-space along the spine.   

     oSurfOri2
         This orientation determines the location of the results with regard to
      the second surface.
      Possible values are as for oSurfOri1.
   
     oSurfCouplOri1
         This orientation determines the location of the results with regard to
      the trihedron defined by the the spine, the normal to the first surface and
      the tangent to the linear profile. Possible values are:   

      * +1 : the output results are such that the triedron is counter clockwise,   

      * -1 : the output results are such that the triedron is clockwise,   

      * 0  : no orientation is specified, all the results are output,   

      * 2  : the orientation of the trihedron changes along the spine.
   
     oSurfCouplOri2
         This orientation determines the location of the results with regard to
      the trihedron defined by the the spine, the normal to the second surface and
      the tangent to the linear profile.
      Possible values are as for oSurfCouplOri1.
   
     oNo
         Given the previous orientations, solution number in a distance ordered list.

   **Parameters:**

     oVal1
      The solution number (from 1 to n)
 
     oVal2
      In the example, the shell orientation : -1, +1 or 0 (both +1 and -1)
 
     val3
      In the example, the wire orientation : -1, +1 or 0 (both +1 and -1)

   **Parameters:**

     iLoc
     The draft angle location position in the list
 
     opIAElement
     The geometric element at that location and where the draft angle applies
 
     oAngle
     The draft angle

   **Parameters:**

     oCount
      The draft angle location list size

   **Parameters:**

     oFirstType
     The first length definition type
    
Legal length definition types are:
 
   **Parameters:**

     oLength1
      The length law start value
 
     oLength2
      The length law end value
 
     oLawType
      The length law type
   
Legal length law type values are: 
 
   **Parameters:**

     iI
       The length value index

   **Returns:** 
       The length value

   **Parameters:**

     oFirstType
         First type of law.
   
     oSecondType
         Second type of law.
   oFirstType and oSecondType = 0 : Undefined law type
								 = 1 : Constant law type
								 = 2 : Linear law type
								 = 3 : S law type
								 = 4 : Law specified by a GSD law feature
								 = 5 : Law specified by a set of points and parameters

   **Deprecated:** 
    V5R16 CATHybridShapeSweepLine#GetRelimiters
 Retrieves the elements relimiting the spine (or the default spine).
 
   **Parameters:**

     opIAElem1
       The first relimiting feature (plane or point)
 
     opIAElem2
      The second relimiting feature (plane or point)

   **Parameters:**

     oAng
       The number of angles

   **Parameters:**

     oNum
       The number of guide curves

   **Parameters:**

     oNum
       The number of guides surfaces

   **Parameters:**

     oLen
       The number of lengths

   **Parameters:**

     opIAElem1
       The first relimiting feature (plane or point)
 
     opOrient1
      Split direction for the first relimitation  

   0 means that the beginning of the spine (considering its orientation) is removed, 1 means that the end of the spine is removed
 
     opIAElem2
      The second relimiting feature (plane or point)
 
     opOrient2
      Split direction for the second relimitation

   **Parameters:**

     oSecondType
     The second length definition type
    
Legal length definition types are:
 
   **Parameters:**

     oLength1
      The length law start value
 
     oLength2
      The length law end value
 
     oLawType
      The length law type
   
Legal length law type values are: 
 
   **Parameters:**

     iElem
         Geometrical element
   
     iAngle
         Angular parameter
   
     iPos
         Position in lists.
 To insert in the beginning of the list put iPos = 0.

   **Parameters:**

     iPos
     The position in the list of the draft angle location to remove

   **Parameters:**

     iI
       The angle value index
 
     iElem
       The angle value

   **Parameters:**

     iStartAng
      The angular law start value
 
     iEndAng
      The angular law end value
 
     iLawType
      The angular law type
   
Legal angular law type values are: 
 
   **Parameters:**

     iSurfOri1
         This orientation determines the location of the results with regard to
      the first surface. Possible values are:   

      * +1 : the result is in the semi-space defined by the normal to the surface,   

      * -1 : the result is in the semi-space defined by the opposite to the normal to the ,   

      * 0  : no orientation is specified, all the results are output,   

      * 2  : the result changes of semi-space along the spine.   

     iSurfOri2
         This orientation determines the location of the results with regard to
      the second surface.
      Possible values are as for iSurfOri1.
   
     iSurfCouplOri1
         This orientation determines the location of the results with regard to
      the trihedron defined by the the spine, the normal to the first surface and
      the tangent to the linear profile. Possible values are:   

      * +1 : the output results are such that the triedron is counter clockwise,   

      * -1 : the output results are such that the triedron is clockwise,   

      * 0  : no orientation is specified, all the results are output,   

      * 2  : the orientation of the trihedron changes along the spine.
   
     iSurfCouplOri2
         This orientation determines the location of the results with regard to
      the trihedron defined by the the spine, the normal to the second surface and
      the tangent to the linear profile.
      Possible values are as for iSurfCouplOri2.
   
     iNo
         Given the previous orientations, solution number in a distance ordered list.

   **Parameters:**

     iVal1
      The solution number (from 1 to n)
 
     iVal2
      In the example, the shell orientation : -1, +1 or 0 (both +1 and -1)
 
     iVal3
      In the example, the wire orientation : -1, +1 or 0 (both +1 and -1)

   **Parameters:**

     iFirstType
     The first length definition type
    
Legal length definition types are:
 
   **Parameters:**

     iLength1
      The length law start value
 
     iLength2
      The length law end value
 
     iLawType
      The length law type
   
Legal length law type values are: 
 
   **Parameters:**

      iLength
       The deviation value

   **Parameters:**

     iI
       The linear value index
 
     iElem
       The linear value

   **Parameters:**

     iFirstType
         First type of law.
   
     iSecondType
         Second type of law.
   iFirstType and iSecondType = 0 : Undefined law type
								 = 1 : Constant law type
								 = 2 : Linear law type
								 = 3 : S law type
								 = 4 : Law specified by a GSD law feature
								 = 5 : Law specified by a set of points and parameters

   **Deprecated:** 
    V5R16 CATHybridShapeSweepLine#SetRelimiters
 Sets the elements relimiting the spine (or the default spine).
 
   **Parameters:**

     ipIAElem1
       The first relimiting feature (plane or point)
 
     ipIAElem2
      The second relimiting feature (plane or point)

   **Parameters:**

     ipIAElem1
    	  The first relimiting feature (plane or point)
  
     ipOrient1
      Split direction for the first relimitation  

   0 means that the beginning of the spine (considering its orientation) is removed, 1 means that the end of the spine is removed
  
     ipIAElem2
      The second relimiting feature (plane or point)
  
     ipOrient2
      Split direction for the second relimitation

   **Parameters:**

     iSecondType
     The second length definition type
    
Legal length definition types are:
 
   **Parameters:**

     iLength1
      The length law start value
 
     iLength2
      The length law end value
 
     iLawType
      The length law type
   
Legal length law type values are: 
 
   **Parameters:**

      iAngle
       The angle numerical value

---
