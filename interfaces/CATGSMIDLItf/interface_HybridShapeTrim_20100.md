# HybridShapeTrim (Object)

*** Represents the hybrid shape trim object.***  

 **Role**: To access the data of the hybrid shape trim object.
 This data includes:
 
 - The first element (surface or curve) to be trimmed
 - The second element (surface or curve) to be trimmed 
 - The orientation corresponding to the first element
 - The orientation corresponding to the second element
 
 Use the CATIAHybridShapeFactory to create a HybridShapeTrim object.
 
   **See also:** 

---

 ## Property Index
 
    [**AutomaticExtrapolationMode**](#AutomaticExtrapolationMode)
  Gets or sets the automatic extrapolation mode status.
 
    [**Connex**](#Connex)
  Gets or sets connected mode.
 
    [**FirstElem**](#FirstElem)

    [**FirstOrientation**](#FirstOrientation)

    [**IntersectionComputation**](#IntersectionComputation)
  Gets or sets Intersection computation mode.
 
    [**KeepAllPieces**](#KeepAllPieces)
  Gets or Sets keep all pieces mode.
 
    [**Manifold**](#Manifold)
  Gets or sets manifold mode.
 
    [**Mode**](#Mode)
  Gets or sets Trim mode.
 
    [**SecondElem**](#SecondElem)

    [**SecondOrientation**](#SecondOrientation)

    [**Simplify**](#Simplify)
  Returns or sets whether the simplification of the resulting topology is or should be activated.
 
    [**Support**](#Support)
  Returns or sets the support element.

 ## Method Index
 
    [**AddElementToKeep**](#AddElementToKeep)
  Adds an element to specifications.
 
    [**AddElementToRemove**](#AddElementToRemove)
  Adds an element to specifications.
 
    [**AddPieceCutter**](#AddPieceCutter)
  Add piece Cutting element and its orientation.
 
    [**GetElem**](#GetElem)
  Gets the trimmed feature at a given index.
 
    [**GetKeptElem**](#GetKeptElem)
  Gets the kept feature at a given index.
 
    [**GetNbElem**](#GetNbElem)
  Gets the number of elements: couple(element, index of portion to keep on element).
 
    [**GetNbElementsToKeep**](#GetNbElementsToKeep)
  Gets the number of elements to keep.
 
    [**GetNbElementsToRemove**](#GetNbElementsToRemove)
  Gets the number of elements to remove.
 
    [**GetNextOrientation**](#GetNextOrientation)
  Gets Orientation used to compute the feature, referring to the next trimmed element.
 
    [**GetPieceCutter**](#GetPieceCutter)
  Gets piece Cutting element and its orientation.
 
    [**GetPieceDiscriminationIndex**](#GetPieceDiscriminationIndex)
  Gets the discrimination index.
 
    [**GetPieceNbCutters**](#GetPieceNbCutters)
  Gets the number of cutters of a piece.
 
    [**GetPortionToKeep**](#GetPortionToKeep)
  Gets a portion to keep number, giving the index of the element.
 
    [**GetPreviousOrientation**](#GetPreviousOrientation)
  Gets Orientation used to compute the feature, referring to the previous trimmed element.
 
    [**GetRemovedElem**](#GetRemovedElem)
  Gets the removed feature at a given index.
 
    [**InvertFirstOrientation**](#InvertFirstOrientation)

    [**InvertSecondOrientation**](#InvertSecondOrientation)

    [**RemoveElementToKeep**](#RemoveElementToKeep)
  Removes an element from specifications.
 
    [**RemoveElementToRemove**](#RemoveElementToRemove)
  Removes an element from specifications.
 
    [**RemovePieceCutter**](#RemovePieceCutter)
  Remove piece Cutting element and its orientation.
 
    [**SetElem**](#SetElem)
  Modifies the trimmed feature at a given index.
 
    [**SetNextOrientation**](#SetNextOrientation)
  Sets the orientation used to compute the feature, referring to the next trimmed element.
 
    [**SetPieceDiscriminationIndex**](#SetPieceDiscriminationIndex)
  Sets the discrimination index.
 
    [**SetPortionToKeep**](#SetPortionToKeep)
  Sets a portion to keep number in Pieces mode.
 
    [**SetPreviousOrientation**](#SetPreviousOrientation)
  Sets the orientation used to compute the feature, referring to the previous trimmed element.

 ## Properties   

   **Deprecated:** 
    V5R17 CATIAHybridShapeTrim#GetElem
 Returns or sets  the first element to be trimmed.
 
   Example:  


   **Deprecated:** 
    V5R17 CATIAHybridShapeTrim#GetPreviousOrientation
 Returns or sets the first orientation used to compute the trim.

 **Role**: 
 The orientation specifies the kept parts of the first element to be trimmed. 
  
  When trimming surfaces: 
   
    If orientation value is 1: kept parts are specified by the "natural" normal
        to the second object 
    If orientation value is -1: kept parts are specified by the inverse of
        the "natural" normal to the second object

  When trimming curves:
     
    If orientation value is 1: kept parts are from the beginning of the curve
        to the first intersection, and, if there is one, from the second to the
        third intersection and so on until the end of the curve 
    If orientation value is -1: kept parts are from the first intersection
        to the second (if there is one), and, if there is one, from the third to
        the fourth and so on until the end of the curve. 

   Example:  


   **Deprecated:** 
    V5R17 CATIAHybridShapeTrim#GetElem
 Returns or sets the second element to be trimmed.
 
   Example:  


   **Deprecated:** 
    V5R17 CATIAHybridShapeTrim#GetPreviousOrientation
 Returns or sets the second orientation used to compute the trim.

 **Role**:
 The orientation specifies the kept parts of the second element to be trimmed. 
  
  When trimming surfaces: 
   
    If orientation value is 1: kept parts are specified by the "natural" normal
        to the first object 
    If orientation value is -1: kept parts are specified by the inverse of
        the "natural" normal to the first object

  When trimming curves:
     
    If orientation value is 1: kept parts are from the beginning of the curve
        to the first intersection, and, if there is one, from the second to the
        third intersection and so on until the end of the curve 
    If orientation value is -1: kept parts are from the first intersection
        to the second (if there is one), and, if there is one, from the third to
        the fourth and so on until the end of the curve. 

   Example:  


 ## Methods   

   **Parameters:**

     iElement
      Element to keep.

   **Parameters:**

     iElement
      Element to remove.

   **Parameters:**

     iRank
         Index of the trimmed element (piece)
   
     iCutterElemIdx
        index is the index of input shell
     except in case of multiple intersection between shells
     where Index=IndexInputShell+NbInputShells*(1-iw) 
     (whith iw=1... : wire index in case of multiple intersection)
   
     iOrientation
         cutter element orientation

   **Parameters:**

     iRank
         Index of one of the trimmed features  
   
     oElem
         trimmed feature

   **Parameters:**

     oElem
         Kept feature 
   
     iRank
         Index of one of the kept features

   **Parameters:**

     oNbElem
         Number of elements

   **Parameters:**

     oNbElementsToKeep
         Number of elements to keep

   **Parameters:**

     oNbElementsToRemove
         Number of elements to remove

   **Parameters:**

     iRank
          index (of one of the trimmed features) - 1
      iRank must be greater than 1 and lower than the number of elements - 1 
   
     oOrientation
           Orientation

   **Parameters:**

     iRank
         Index of the trimmed element (piece)
   
     oCutterElemIdx
        index is the index of input shell
     except in case of multiple intersection between shells
     where Index=IndexInputShell+NbInputShells*(1-iw) 
     (whith iw=1... : wire index in case of multiple intersection)
   
     oCutterElem
         cutter element
   
     oOrientation
         cutter element orientation

   **Parameters:**

     iRank
       Index of the trimmed element (piece)
   
     oIndex
       Discrimination Index
    Used to discrimine pieces when cutters orientations are not enough

   **Parameters:**

     oNbCutters
         Number of cutters (except in case of multiple intersection between shells)

   **Parameters:**

     oPortionNumber
         Index of portion to keep on the element
   
     iRank
         Index of the trimmed element

   **Parameters:**

     iRank
          index (of one of the trimmed features) - 1
      iRank must be greater than 1 and lower than the number of elements - 1 
   
     oOrientation
           Orientation

   **Parameters:**

     oElem
         Removed feature 
   
     iRank
         Index of one of the removed features

   **Deprecated:** 
    V5R17 CATIAHybridShapeTrim#SetPreviousOrientation
 Inverts the first orientation used to compute the trim. 
 
   Example:  


   **Deprecated:** 
    V5R17 CATIAHybridShapeTrim#SetPreviousOrientation
 Inverts the second orientation used to compute the trim. 
 This example inverts the first orientation to compute
 the `hybTrim` hybrid shape trim object.


   **Parameters:**

     iRank
      Index of the kept element.

   **Parameters:**

     iRank
      Index of the removed element.

   **Parameters:**

     iRank
         Index of the trimmed element (piece)
   
     iCutterIndex
         Index in cutters list

   **Parameters:**

     iRank
         Index of one of the trimmed features  
   
     iElem
         trimmed feature

   **Parameters:**

     iRank
          index (of one of the trimmed features) - 1
      iRank must be greater than 1 and lower than the number of elements - 1 
   
     iOrientation
           Orientation

   **Parameters:**

     iRank
       Index of the trimmed element (piece)
   
     iIndex
       Discrimination Index
    Used to discrimine pieces when cutters orientations are not enough

   **Parameters:**

     iRank
         Index of the trimmed element
   
     iPortionNumber
         Index of portion to keep on the element

   **Parameters:**

     iRank
          index (of one of the trimmed features) - 1
      iRank must be greater than 1 and lower than the number of elements - 1 
   
     iOrientation
           Orientation

---
