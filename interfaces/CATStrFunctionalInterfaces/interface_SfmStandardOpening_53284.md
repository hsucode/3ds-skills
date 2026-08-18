# SfmStandardOpening (Object)

*** Defines Edition Techniques for Standard Openings.***  

---

 ## Method Index
 
    [**GetContour**](#GetContour)
   Gets Contour Information for Standard Opening.
 
    [**GetPositioningStrategy**](#GetPositioningStrategy)
   Gets the list of Position Strategy Parameters.
 
    [**SetContour**](#SetContour)
   Sets Contour Information for Standard Opening.
 
    [**SetPositioningStrategy**](#SetPositioningStrategy)
   Sets the Position Strategy and Positin Strategy Parameters.

 ## Methods   

   **Parameters:**

     oContourName
    [out]     The name of the Standard Opening contour for this opening.
 
     oListContourParams
    [out]      A list of volatile objects (accessed through CATIAParameter)
      specifying Cke parameters controlling the size of this contour.
      The Cke parameters are retrieved using the CATIAParameter interface.
      These Cke parameters are normally persistent parameter objects in the model (if they have been stored),
      but in some cases, these may be volatile parameters. 
      The parameters are locked if they cannot be modified.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example retrieves the contour information for standard opening.


   **Parameters:**

     oPosStrategyName
    [out]     The name of the Standard Opening Position Strategy for this opening.
 
     oListPosParams
    [out]   A list of the parameter group objects defining the Positioning Specification.
   The number and types of objects in this list depend on the Positioning Strategy name.

   **See also:** 
   
   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example retrieves the Position Strategy information for existing standard opening.


   **Parameters:**

     iContourName
    [in]     The name of the Standard Opening contour for this opening.
 
     iListContourParams
    [in]      A list of volatile objects (accessed through CATIAParameter)
      specifying Cke parameters controlling the size of this contour.
      The Cke parameters are retrieved using the CATIAParameter interface.
      These Cke parameters are normally persistent parameter objects in the model (if they have been stored),
      but in some cases, these may be volatile parameters. 
      The parameters are locked if they cannot be modified.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example changes the parameter values for existing opening created using "Sfm_rect" contour.


   **Parameters:**

     iPosStrategyName
    [in]     The name of the Standard Opening Position Strategy for this opening.
 
     iListPosParams
    [in]   A list of the parameter group objects defining the Positioning Specification.
   The number and types of objects in this list depend on the Positioning Strategy name.

   **See also:** 
   
   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example modifies the Position Strategy Parameters for existing standard opening created using CATSfmPosOffsetOffset.


---
