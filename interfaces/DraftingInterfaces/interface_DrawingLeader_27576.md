# DrawingLeader (Object)

***  Represents a drawing leader in a drawing view.***  

---

 ## Property Index
 
    [**AllAround**](#AllAround)
  Returns or sets the status of all around.
 
    [**AnchorPoint**](#AnchorPoint)
  Returns or sets anchor point.
 
    [**HeadSymbol**](#HeadSymbol)
  Returns or sets symbol type of head side.
 
    [**HeadTarget**](#HeadTarget)
  Returns or sets target element of head side.
 
    [**Leaders**](#Leaders)
  Returns the secondary drawing leader collection of the drawing leader.
 
    [**NbInterruption**](#NbInterruption)
  Returns the number of interruptions of leader path.
 
    [**NbPoint**](#NbPoint)
  Returns the number of points of leader path.

 ## Method Index
 
    [**AddInterruption**](#AddInterruption)
  Add an interruption to an leader.
 
    [**AddPoint**](#AddPoint)
  Add a point to an leader.
 
    [**GetInterruptions**](#GetInterruptions)
  Get leader path.
 
    [**GetPoint**](#GetPoint)
  Get leader point coordinates.
 
    [**GetPoints**](#GetPoints)
  Get leader path.
 
    [**ModifyPoint**](#ModifyPoint)
  Modify a point of an leader.
 
    [**RemoveInterruption**](#RemoveInterruption)
  Remove an interruption to an leader.
 
    [**RemovePoint**](#RemovePoint)
  Remove a point from an leader.

 ## Properties   

 **Example:**
 
 This example retrieves the status of all around on MyLeader drawing leader.


 **Example:**
 
 This example retrieves the anchor point on MyLeader drawing leader.


 **Example:**
 
 This example retrieves the symbol type of head side on MyLeader drawing leader.


 **Example:**
 
 This example retrieves the target element of head side on MyLeader drawing leader.


 **Example:**
 
 This example retrieves in LeaderCollection the collection of
 leaders of the Myleader drawing leader.


 **Example:**
 
 This example retrieves the number of interruptions on MyLeader drawing leader.


 **Example:**
 
 This example retrieves the number of points on MyLeader drawing leader.


 ## Methods   

   **Parameters:**

     iFirstPointX
      X coordinates of first point.
 
     iFirstPointY
      Y coordinates of first point.
 
     iSecondPointX
      X coordinates of second point.
 
     iSecondPointY
      Y coordinates of second point.
 
 **Example:**
 
 This example adds an interruption to MyLeader.


   **Parameters:**

     iNum
      Point number. Point will be inserted at iNum+1 position.
 
     iX
      X coordinates of point to add.
 
     iY
      Y coordinates of point to add.
 
 **Example:**
 
 This example adds a point to MyLeader.


   **Parameters:**

     oInterruptions
      List of interruptions coordinates (X1,Y1,X2,Y2,.....Xn,Yn).

   **Returns:** 
    oNbInterruptions   Number of interruptions.
 
 **Example:**
 
 This example gets interruptions of MyLeader path.


   **Parameters:**

     iNum
      Point number.
 
     oX
      X coordinates of point.
 
     oY
      Y coordinates of point.
 
 **Example:**
 
 This example gets a point to MyLeader.


   **Parameters:**

     oPoints
      List of points coordinates (X1,Y1,X2,Y2,.....Xn,Yn).

   **Returns:** 
    oNbPoints   Number of points.
 
 **Example:**
 
 This example gets points of MyLeader path.


   **Parameters:**

     iNum
      Point number to modify.
 
     iX
      X coordinates of new point.
 
     iY
      Y coordinates of new point.
 
 **Example:**
 
 This example modifys a point to MyLeader.


   **Parameters:**

     iNum
      Interruption number to delete.
   - If iNum equals to 0, all interruptions will be removed. 
 
 **Example:**
 
 This example removes an interruption from MyLeader.


   **Parameters:**

     iNum
      Point number to delete.
 
 **Example:**
 
 This example removes a point from MyLeader.


---
