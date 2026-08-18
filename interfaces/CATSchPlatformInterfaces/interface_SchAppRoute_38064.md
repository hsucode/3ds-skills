# SchAppRoute (Object)

***  Manage a schematic route.***  

---

 ## Method Index
 
    [**AppBreak**](#AppBreak)
  Break the application route into 2 routes.
 
    [**AppCreateLocalReference**](#AppCreateLocalReference)
  Make a local route reference in another document by copying an 
 existing one in the current document.
 
    [**AppOKToBranch**](#AppOKToBranch)
  Query whether it is OK to create branch.
 
    [**AppOKToBreak**](#AppOKToBreak)
  Query whether it is OK to break.
 
    [**AppOKToConcatenate**](#AppOKToConcatenate)
  Query whether it is OK to concatenate.
 
    [**AppOKToModifyPoints**](#AppOKToModifyPoints)
  Query whether it is OK to modify (add or remove) the points.
 
    [**AppPostBreakProcess**](#AppPostBreakProcess)
  Post process after breaking an application route into 2 pieces.
 
    [**AppPostConcatenateProcess**](#AppPostConcatenateProcess)
  Post process after concatenate 2 application routes into one.

 ## Methods   

   **Parameters:**

     oNewAppRoute
      New application route

   Example:  


   **Parameters:**

     iDocumentToPutCopyIn
      Pointer to the document to make the copy in
 
     oSchAppRoute
      Pointer to the copy.

   Example:  


   **Parameters:**

     iBranchClassType
      Class type of the branch to create.
 
     oBYes
      If TRUE, then it is OK to create a branch from an application route

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to break the application route

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to concatenate the application route
   with another

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to add or remove the points from the application
   route

   Example:  


   **Parameters:**

     iOldAppRoute
      The old application route object
 
     iNewAppRoute
      The new Application route object

   Example:  


   **Parameters:**

     iSchRoute2
      Second route 
   to be concatenate to this. This route will be deleted.

   Example:  


---
