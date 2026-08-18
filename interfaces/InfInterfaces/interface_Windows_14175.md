# Windows (Object)

 A collection of all the Window objects currently managed by the
 application.  

---

 ## Method Index
 
    [**Arrange**](#Arrange)
  Arranges all the windows of the collection.
 
    [**Item**](#Item)
  Returns a window using its index or its name from the Windows collection.

 ## Methods   

   **Parameters:**

     iStyle
      The arrangement style to take into account to arrange the windows

 **Example:**
 
 The following example arranges all the windows in the Windows
 collection, according to the catArrangeCascade style.


   **Parameters:**

     iIndex
      The index or the name of the window to retrieve from
   the collection of windows.
   As a numerics, this index is the rank of the window
   in the collection.
   The index of the first window in the collection is 1, and
   the index of the last window is Count.
   As a string, it is the name you assigned to the window using
   the 

 property. 
   **Returns:** 
    The retrieved window 
 **Example:**
 
 This example returns in ThisWindow the third window
 in the collection, and in ThatWindow the window named
 MyWindow.


---
