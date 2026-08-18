# HybridShapeSpine (Object)

*** Represents the hybrid spine curve feature object.***  

 **Role**:Use the CATIAHybridShapeFactory to create a HybridShapeSpine object.
 
   **See also:** 

---

 ## Property Index
 
    [**Orientation**](#Orientation)
  Gets or Sets the orientation.
 
    [**StartPoint**](#StartPoint)
  Retuns or sets  the start point of the spine.

 ## Method Index
 
    [**AddGuide**](#AddGuide)
  Adds a guide to the spine curve.
 
    [**AddSection**](#AddSection)
  Adds a section or a plane to the spine curve.
 
    [**GetGuide**](#GetGuide)
  Retrieves a guide .
 
    [**GetNumberOfGuides**](#GetNumberOfGuides)
  Retrieves number of guides in a spine curve.
 
    [**GetNumberOfSections**](#GetNumberOfSections)
  Retrieves number of sections in a spine curve.
 
    [**GetSection**](#GetSection)
  Retrieves a section or a plane.
 
    [**ModifyGuideCurve**](#ModifyGuideCurve)
  Modifies a guide from the spine curve.
 
    [**ModifySectionCurve**](#ModifySectionCurve)
  Modifies a section or a plane from the spine curve.
 
    [**RemoveGuide**](#RemoveGuide)
  Removes a guide from the spine curve.
 
    [**RemoveSection**](#RemoveSection)
  Removes a section or a plane from the spine curve.
 
    [**SetStartPoint**](#SetStartPoint)
  Sets the start point of the spine curve.

 ## Properties   

 ## Methods   

   **Parameters:**

     iGuide
        The guide curve to be added

   **Parameters:**

     iSection
        The section curve or plane to be added  

Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iIdx
       The index of the guide
 
     opIAGuide
       The guide retrieved

   **Parameters:**

     oNbGuides
       Number of guides in a spine curve

   **Parameters:**

     oNbSections
       Number of sections in a spine curve

   **Parameters:**

     iIdx
       The index of the section
 
     oSection
       The section retrieved

   **Parameters:**

     ipIAGuide
       The guide curve to be replaced.
 
     ipIANewGuide
       The new guide curve or plane which replaces the old one.

   **Parameters:**

     ipIASection
       The section curve or plane to be replaced.
 
     ipIANewSection
       The new section curve or plane which replaces the old one.

   **Parameters:**

     iGuide
         The guide curve to be removed.

   **Parameters:**

     iSection
       The section curve or plane to be removed.
   
Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iPoint
         The point to be set as the spine curve start point.
   
Sub-element(s) supported (see 

 object):  
.

---
