# Move (Object)

 Represents an object associated with any kind of objects which
 retrieves the corresponding movable object.  

 An object can be moved only if it is independent from other objects.
 For example, a pad can be moved, and is as such a movable object,
 while an edge cannot be moved individually.
 It should be moved with all the objects making up the pad to which
 it belongs as a whole.
 In this case, the underlying edge's movable object is the pad.---

 ## Property Index
 
    [**MovableObject**](#MovableObject)
  Returns the movable object associated with the used object.

 ## Method Index
 
    [**Apply**](#Apply)
    Applies a move transformation to a movable object.

 ## Properties   

 **Example:**
 
 This example retrieves the myMovableObject from 
 Move object associated with MyObject.


 ## Methods   

   **Parameters:**

     TransformationArray
      The linear transformation array initialized successively by the
   four columns of the transformation matrix.
   The first nine components represent the rotation matrix.
   The last three components represent the translation vector.

   Example:  


---
