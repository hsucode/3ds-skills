# AssemblySplit (Object)

*** Represents the AssemblySplit object.***  

---

 ## Property Index
 
    [**SplittingComponent**](#SplittingComponent)
  Returns the component containing the splitting element.
 
    [**SplittingElement**](#SplittingElement)
  Returns the splitting element.
 
    [**SplittingSide**](#SplittingSide)
  Returns or sets the splitting side.

 ## Method Index
 
    [**ModifySplittingElement**](#ModifySplittingElement)
  Replaces the splitting element by a new one.

 ## Properties   

 **Example:**
 The following example retrieves in sptComponent the splitting component
 containing the splitting element of the assembly split assemblySplit:


 **Example:**
 The following example retrieves in sptElement the splitting element
 of the assembly split assemblySplit:


 **Example:**
 The following example returns in sptSide the splitting side
 of the assembly split assemblySplit, and then sets it to
 catPositiveSide:


 ## Methods   

   **Parameters:**

     iSplittingElement
      The new face or plane that will split the current body
 
     iSplittingElemComp
      The component that contains the new splitting element

 **Example:**
 The following example replaces the existing splitting element of the
 assembly split assemblySplit by sptElem contained in 
 the sptComponent splitting component


---
