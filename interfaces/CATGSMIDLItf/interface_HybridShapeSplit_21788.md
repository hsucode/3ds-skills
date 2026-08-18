# HybridShapeSplit (Object)

*** Represents the hybrid shape split feature object.***  

 **Role**: To access data of the hybrid shape split feature.
 This data includes:
 
 -  The element to be cut (surface or curve) 
 -  The cutting element ( surface, curve or point) 
 -  An orientation to specify which side has to be kept 
 
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
 
   **See also:** 

---

 ## Property Index
 
    [**AutomaticExtrapolationMode**](#AutomaticExtrapolationMode)
  Gets or sets the automatic extrapolation mode status.
 
    [**BothSidesMode**](#BothSidesMode)
  Gets or sets both sides computation mode.
 
    [**CuttingElem**](#CuttingElem)
  Returns or sets  the cutting element.
 
    [**ElemToCut**](#ElemToCut)
  Returns or sets the element to cut.
 
    [**ExtrapolationType**](#ExtrapolationType)
  Gets or sets the extrapolation type.
 
    [**IntersectionComputation**](#IntersectionComputation)
  Gets or sets Intersection computation mode.
 
    [**Orientation**](#Orientation)
  Returns or sets the orientation used to compute the split.
 
    [**Support**](#Support)
  Returns or sets the support element.
 
    [**VolumeResult**](#VolumeResult)
  Returns or sets the Result Type.

 ## Method Index
 
    [**AddCuttingElem**](#AddCuttingElem)
  Adds a cutting feature.
 
    [**AddElementToKeep**](#AddElementToKeep)
  Adds an element to specifications.
 
    [**AddElementToRemove**](#AddElementToRemove)
  Adds an element to specifications.
 
    [**GetCuttingElem**](#GetCuttingElem)
  Gets the cutting feature at a given index (a point, a curve or a surface).
 
    [**GetIntersection**](#GetIntersection)
  Gets the intersection at a given index.
 
    [**GetKeptElem**](#GetKeptElem)
  Gets the kept feature at a given index.
 
    [**GetNbCuttingElem**](#GetNbCuttingElem)
  Gets the number of cutting features.
 
    [**GetNbElementsToKeep**](#GetNbElementsToKeep)
  Gets the number of elements to keep.
 
    [**GetNbElementsToRemove**](#GetNbElementsToRemove)
  Gets the number of elements to remove.
 
    [**GetOrientation**](#GetOrientation)
  Gets Orientation used to compute the split.
 
    [**GetOtherSide**](#GetOtherSide)
  Gets the other side.
 
    [**GetRemovedElem**](#GetRemovedElem)
  Gets the removed feature at a given index.
 
    [**InvertOrientation**](#InvertOrientation)
  Inverts the orientation used to compute the split.
 
    [**RemoveCuttingElem**](#RemoveCuttingElem)
  Removes a cutting feature.
 
    [**RemoveElementToKeep**](#RemoveElementToKeep)
  Removes an element from specifications.
 
    [**RemoveElementToRemove**](#RemoveElementToRemove)
  Removes an element from specifications.
 
    [**SetOrientation**](#SetOrientation)
  Sets the orientation used to compute the split.

 ## Properties   

 **Example**:
 
 This example retrieves in `Element` the element to cut for the `Split` hybrid shape feature.


 **Example**
 
 This example retrieves in `OrientValue` the orientation value for the `Split` hybrid shape feature.


 **Example**:
 This example retrieves in `ResultType` the result type for the
 `Split` hybrid shape feature.


 ## Methods   

   **Parameters:**

     iElem
         cutting feature 
   
     iOrientation
          Orientation
      iOrientation =  1 : SameOrientation
					 = -1 : InvertOrientation
					 =  2 : KoOrientation

   **Parameters:**

     iElement
      Element to keep.

   **Parameters:**

     iElement
      Element to remove.

   **Parameters:**

     oElem
         cutting feature 
   
     iRank
         Index of one of the cutting features

   **Parameters:**

     oElem
         Intersection
   
     iRank
         Index of one of the intersection features

   **Parameters:**

     oElem
         Kept feature 
   
     iRank
         Index of one of the kept features

   **Parameters:**

     oNbCuttingElem
         Number of  cutting features

   **Parameters:**

     oNbElementsToKeep
         Number of elements to keep

   **Parameters:**

     oNbElementsToRemove
         Number of elements to remove

   **Parameters:**

     oOrientation
           Orientation
   
     iRank
          index of the cutting feature 
      oOrientation =  1 : SameOrientation
					 = -1 : InvertOrientation
					 =  2 : KoOrientation

   **Parameters:**

     oElem
         Other side

   **Parameters:**

     oElem
         Removed feature 
   
     iRank
         Index of one of the removed features

   **Parameters:**

     iElem
         cutting feature

   **Parameters:**

     iRank
      Index of the kept element.

   **Parameters:**

     iRank
      Index of the removed element.

   **Parameters:**

     iOrientation
           Orientation
   
     iRank
          index of the cutting feature 
      iOrientation =  1 : SameOrientation
					 = -1 : InvertOrientation
					 =  2 : KoOrientation

---
