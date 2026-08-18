# Noa (Object)

*** Interface for the TPS Noa object.***  

---

 ## Property Index
 
    [**FlagText**](#FlagText)
  Retrieves or sets Flag Text.
 
    [**Text**](#Text)
  Retrieves or sets Text Representation.

 ## Method Index
 
    [**AddURL**](#AddURL)
  Sets an URL.
 
    [**GetDitto**](#GetDitto)
  Gets the ditto as a DrawingComponent of the Noa entity.
 
    [**GetModifiableText**](#GetModifiableText)
   Gets by  index a  modifiable Text included in the ditto which represents this NOA.
 
    [**GetModifiableTextsCount**](#GetModifiableTextsCount)
   Gets  the  number  of  modifiable  texts  included in the ditto which represents this NOA.
 
    [**GetNbrURL**](#GetNbrURL)

    [**GetNbrURL2**](#GetNbrURL2)
  Gets the number of URL.
 
    [**ModifyURL**](#ModifyURL)
  Modifies an URL.
 
    [**RemoveURL**](#RemoveURL)
  Removes an URL.
 
    [**TPSParallelOnScreen**](#TPSParallelOnScreen)
  Gets the annotation on TPSParallelOnScreen interface.
 
    [**URL**](#URL)
  Retrieves URL.

 ## Properties   

   **Parameters:**

     oText
        Returned text for NOA hidden text.

   **Parameters:**

     oText
        Returned text for graphical representation.

 ## Methods   

   **Parameters:**

     iUrl
      URL to Set

   **Parameters:**

     iIndex
       Index of the modifiable text.
  
     oText
       returns a CATIADrawingText

   **Parameters:**

     oCount
       returns the number of modifiable text included into the ditto which represents this NOA.

   **Deprecated:** 
    V5-6R2017
 This method is replaced by 

   **Parameters:**

     oNumberOfURL
      returns param oNumberOfURL.

   **Parameters:**

     iUrl
      URL to Set.
  
     iIndex
      index of the URL to modify.

   **Parameters:**

     iIndex
      position of the URL to remove.

   **Parameters:**

     iIndex
      Index of URL.
  
     oUrl
      URL

---
