# DrawingArrow (Object)

***  Represents a drawing arrow in a drawing view.***  

---

 ## Property Index
 
    [**HeadSymbol**](#HeadSymbol)
  Returns or sets symbol type of head side.
 
    [**HeadTarget**](#HeadTarget)
  Returns or sets target element of head side.
 
    [**NbInterruption**](#NbInterruption)
  Returns the number of interruptions of arrow path.
 
    [**NbPoint**](#NbPoint)
  Returns the number of points of arrow path.
 
    [**TailSymbol**](#TailSymbol)
  Returns or sets symbol type of tail side.
 
    [**TailTarget**](#TailTarget)
  Returns or sets target element of tail side.

 ## Method Index
 
    [**AddInterruption**](#AddInterruption)
  Add an interruption to an arrow.
 
    [**AddPoint**](#AddPoint)
  Add a point to an arrow.
 
    [**GetInterruptions**](#GetInterruptions)
  Get arrow path.
 
    [**GetPoint**](#GetPoint)
  Get arrow point coordinates.
 
    [**GetPoints**](#GetPoints)
  Get arrow path.
 
    [**ModifyPoint**](#ModifyPoint)
  Modify a point of an Arrow.
 
    [**RemoveInterruption**](#RemoveInterruption)
  Remove an interruption to an arrow.
 
    [**RemovePoint**](#RemovePoint)
  Remove a point from an arrow.

 ## Properties   

 **Example:**
 
 This example retrieves the symbol type of head side on MyArrow drawing arrow.


 **Example:**
 
 This example retrieves the target element of head side on MyArrow drawing arrow.


 **Example:**
 
 This example retrieves the number of interruptions on MyArrow drawing arrow.


 **Example:**
 
 This example retrieves the number of points on MyArrow drawing arrow.


 **Example:**
 
 This example retrieves the symbol type of tail side on MyArrow drawing arrow.


 **Example:**
 
 This example retrieves the target element of tail side on MyArrow drawing arrow.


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
 
 This example adds an interruption to MyArrow.


   **Parameters:**

     iNum
      Point number. Point will be inserted at iNum+1 position.
 
     iX
      X coordinates of point to add.
 
     iY
      Y coordinates of point to add.
 
 **Example:**
 
 This example adds a point to MyArrow.


   **Parameters:**

     oInterruptions
      List of interruptions coordinates (X1,Y1,X2,Y2,.....Xn,Yn).

   **Returns:** 
    oNbInterruptions   Number of interruptions.
 
 **Example:**
 
 This example gets interruptions of MyArrow path.


   **Parameters:**

     iNum
      Point number.
 
     oX
      X coordinates of point.
 
     oY
      Y coordinates of point.
 
 **Example:**
 
 This example gets a point to MyArrow.


   **Parameters:**

     oPoints
      List of points coordinates (X1,Y1,X2,Y2,.....Xn,Yn).

   **Returns:** 
    oNbPoints   Number of points.
 
 **Example:**
 
 This example gets points of MyArrow path.


   **Parameters:**

     iNum
      Point number to modify.
 
     iX
      X coordinates of new point.
 
     iY
      Y coordinates of new point.
 
 **Example:**
 
 This example modifys a point to MyArrow.


   **Parameters:**

     iNum
      Interruption number to delete.
   - If iNum equals to 0, all interruptions will be removed. 
 
 **Example:**
 
 This example removes an interruption from MyArrow.


   **Parameters:**

     iNum
      Point number to delete.
 
 **Example:**
 
 This example removes a point from MyArrow.


---
