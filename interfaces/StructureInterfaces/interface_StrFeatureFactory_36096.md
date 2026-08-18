# StrFeatureFactory (Object)

***  Represents the Factory Object for Structure Features.***  

 The factory is retrieved using the StrPlate or StrMember

 **Example:**
 
 The following example retrieves the Feature factory object from the Selection on ActiveDocument.

""---

 ## Method Index
 
    [**AddCutoutWithAfterFormingMode**](#AddCutoutWithAfterFormingMode)
  Adds a Cutout Feature on Plate/Member using AfterForming Mode.
 
    [**AddCutoutWithBeforeFormingMode**](#AddCutoutWithBeforeFormingMode)
  Adds a Cutout Feature on Plate/Member using BeforeForming Mode.
 
    [**AddNibbling**](#AddNibbling)
  Adds a Coping on Plate or Member.

 ## Methods   

   **Parameters:**

     iContour
    [in]   The Sketch used to create the cutout. This must exist in the document.
 
     iDirection
    [in]   The direction in which the cutout should be created. Valid inputs are line created in sketch,3D Line.
 
     oCutout[out]
   	  The CutOut Feature 
 
     @return
      `S_OK` if everything ran ok.
 
 Example:
 
 This example creates Cutout on Plate. 


   **Parameters:**

     iContour
    [in]   The Sketch used to create the cutout. This must exist in the document
 
     iSurface
    [in]   A Surface on which Plate/Member is created.
 
     oCutout[out]
   	  The CutOut Feature 
 
     @return
      `S_OK` if everything ran ok.
 
 Example:
 
 This example creates Cutout on Member. 


   **Parameters:**

     iListOfLimitingElements
    [in]   List of Limiting elements used for limiting the Plate/Member. Pass only one limit at a time.
 
     iNibblingType
    [in]   Possible Values for Plate:"Remove".
   Possible Values for Member:"Remove","ShortPoint","LongPoint","WeldCut". 
	For Defining further attributes refer CATIAStrNibblingFeature.
 
     oNibblingFeature[out]
   	  The Nibbled Plate/Member.
 
     @return
      `S_OK` if everything ran ok.
 
 Example:
 
 This example creates Coping on Plate.  


---
