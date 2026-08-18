# DrawingDimExtLine (Object)

***   Manages extension lines of a dimension in drawing view.***  

 This interface is obtained from  method.
---

 ## Property Index
 
    [**Color**](#Color)
  Returns or sets color of extension line.
 
    [**ExtLineSlant**](#ExtLineSlant)
  Returns or sets slant angle of extension line.
 
    [**ExtLineType**](#ExtLineType)
  Returns extension line type of dimension.
 
    [**Thickness**](#Thickness)
  Returns or sets thickness of extension line.

 ## Method Index
 
    [**AddInterrupt**](#AddInterrupt)
  Add an interrupt to an extension line.
 
    [**GetFunnel**](#GetFunnel)
  Get funnel infomation of dimension extension line.
 
    [**GetGap**](#GetGap)
  Get gap of dimension extension line.
 
    [**GetGeomInfo**](#GetGeomInfo)
  Get geometrical infomation of dimension extension line.
 
    [**GetInterrupt**](#GetInterrupt)
  Get the number of interruptions stored in each extension lines.
 
    [**GetOverrun**](#GetOverrun)
  Get overrun of dimension extension line.
 
    [**GetVisibility**](#GetVisibility)
  Get visivility of dimension extension line.
 
    [**RemoveInterrupt**](#RemoveInterrupt)
  Remove interruption on extension lines.
 
    [**SetFunnel**](#SetFunnel)
  Set funnel infomation of dimension extension line.
 
    [**SetGap**](#SetGap)
  Set gap of dimension extension line.
 
    [**SetOverrun**](#SetOverrun)
  Set overrun of dimension extension line.
 
    [**SetVisibility**](#SetVisibility)
  Set visivility of dimension extension line.

 ## Properties   

 **Example:**
 
 This example retrieves color of extension line MyExtLine drawing dimension.


 **Example:**
 
 This example retrieves slant angle of extension line MyExtLine drawing dimension.


 **Example:**
 
 This example retrieves extension line type of dimension MyExtLine drawing dimension.


 **Example:**
 
 This example retrieves thickness of extension line MyExtLine drawing dimension.


 ## Methods   

   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     iTwoPoints
      Defines the first and second point of the gap to create. 
 
 **Example:**
 
 This example adds an interrupt to MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     oMode
      funnel inside/outside mode.
 
     oAngle
      funnel angle.
 
     oHeight
      funnel height.
 
     oWidth
      funnel width.
 
 **Example:**
 
 This example gets funnel infomation of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     oGap
      Gap.
 
 **Example:**
 
 This example gets gap of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     oGeomInfos
      List of geometric coordinates (X1,Y1,X2,Y2,X3,Y3).
 
 **Example:**
 
 This example gets geometrical infomation of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     oNbIntOnExtLine
      The number of interruptions.
 
 **Example:**
 
 This example gets the number of interruptions of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     oOverrun
      Overrun
 
 **Example:**
 
 This example gets overrun of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     oGap
      Gap.
 
 **Example:**
 
 This example gets visivility of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
 **Example:**
 
 This example Remove interruption on MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     iMode
      funnel inside/outside mode.
 
     iAngle
      funnel angle.
 
     iHeight
      funnel height.
 
     iWidth
      funnel width.
 
 **Example:**
 
 This example sets funnel infomation of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     iGap
      gap
 
 **Example:**
 
 This example sets gap of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     iOverrun
      Overrun
 
 **Example:**
 
 This example sets overrun of MyExtLine path.


   **Parameters:**

     iIndex
      1: first extension line
   2: second extension line
 
     iExtlineVisibility
      visivility
 
 **Example:**
 
 This example sets visivility of MyExtLine path.


---
