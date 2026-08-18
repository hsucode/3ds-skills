# Shot (Object)

*** The interface to access a CATIAShot.***  

 **Role:** A CATIAShot (or shot) is the base element that  objects are composed of.  For example, when considering a 
 
, each recorded position is a shot.
---

 ## Method Index
 
    [**AppendAbsDatas**](#AppendAbsDatas)
  Appends to the data related to the shot.
 
    [**AppendDatas**](#AppendDatas)
  Appends to the data related to the shot.
 
    [**GetAbsDatas**](#GetAbsDatas)
  Retrieves the data related to the shot.
 
    [**GetDatas**](#GetDatas)
  Retrieves the data related to the shot.
 
    [**GetDuration**](#GetDuration)
  Retrieves the duration (in terms of distance) associated to a shot.
 
    [**GetTechnologicalDatas**](#GetTechnologicalDatas)
  Retrieves all the data associated to the part.
 
    [**SetAbsDatas**](#SetAbsDatas)
  Set the data related to the shot.
 
    [**SetDatas**](#SetDatas)
  Set the data related to the shot.
 
    [**SetDuration**](#SetDuration)
  Sets the duration (in terms of distance) associated to a shot.
 
    [**SetTechnologicalDatas**](#SetTechnologicalDatas)
  Sets all the data associated to the part.

 ## Methods   

   **Parameters:**

     iPosition
       An array of associated values to the shot.  Please note that these values
    are absolute (relative to the world coordinate system), specifically to 
    where the object started from.

   **Parameters:**

     iPosition
       An array of associated values to the shot.  Please note that these values
    are relative to the position of object, specifically to where the object
    started from.

   **Parameters:**

     iIndex
       A shot can have more than one piece of data associated to it.  The value
    of iIndex refers to which specific data item to retrieve.  The
    legal values of iIndex correspond to the rank of the data item (that is
    the 0 for the first item, 1 for the second item).

   **Returns:** 
    An array of associated values to the shot.

   **Parameters:**

     iIndex
       A shot can have more than one piece of data associated to it.  The value
    value of iIndex refers to which specific data item to retrieve.  The
    legal values of iIndex correspond to the rank of the data item (that is
    the 0 for the first item, 1 for the second item).

   **Returns:** 
    An array of associated values to the shot.

   **Parameters:**

     oTime
       The duration (distance) of a shot.

   **Parameters:**

     iPosition
       An array of associated values to the shot.  Please note that these values
    are absolute (relative to the world coordinate system), specifically to 
    where the object started from.

   **Parameters:**

     iPosition
       An array of associated values to the shot.  Please note that these values
    are relative to the position of object, specifically to where the object
    started from.

   **Parameters:**

     oTime
       The duration (distance) of a shot.
