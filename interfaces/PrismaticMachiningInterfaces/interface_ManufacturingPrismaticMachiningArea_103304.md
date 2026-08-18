# ManufacturingPrismaticMachiningArea (Object)

*** ManufacturingPrismaticMachiningArea defines a set of properties and methods.***  

---

 ## Property Index
 
    [**BottomType**](#BottomType)
  Returns or sets the Hardness Mode on Bottom of a Manufacturing Prismatic Machining Area.
 
    [**ContoursCount**](#ContoursCount)
  Retreives the number of Contour of a Manufacturing Prismatic Machining Area.
 
    [**IslandsCount**](#IslandsCount)
  Retreives the number of Island of a Manufacturing Prismatic Machining Area.
 
    [**TopType**](#TopType)
  Returns or sets the Hardness Mode on top of a Manufacturing Prismatic Machining Area.
 
    [**Type**](#Type)
  Returns or sets the Type of a Manufacturing Prismatic Machining Area.

 ## Method Index
 
    [**GetContourSide**](#GetContourSide)
  Gets the side of one contour of a Manufacturing Prismatic Machining Area.
 
    [**GetGeometriesAquisitionMode**](#GetGeometriesAquisitionMode)
  Gets the aquisition mode of one geometry of a Manufacturing Prismatic Machining Area.
 
    [**IsContourClosed**](#IsContourClosed)
  Return the status of one contour of a Manufacturing Prismatic Machining Area : closed or open.
 
    [**RemoveAllGeometry**](#RemoveAllGeometry)
  Removes all the geometry of a specified type linked to a Manufacturing Prismatic Machining Area.
 
    [**SetClosedContourSide**](#SetClosedContourSide)
  Sets the side of one closed contour of a Manufacturing Prismatic Machining Area.
 
    [**SetContourSide**](#SetContourSide)
  Sets the side of one contour of a Manufacturing Prismatic Machining Area.
 
    [**SetGeometries**](#SetGeometries)
  Sets or adds geometry in a collection of a specified type to a Manufacturing Prismatic Machining Area.
 
    [**SetGeometry**](#SetGeometry)
  Sets a geometry of a specified type to a Manufacturing Prismatic Machining Area.
 
    [**SetOpenContourSide**](#SetOpenContourSide)
  Sets the side of one  open contour of a Manufacturing Prismatic Machining Area.

 ## Properties   

 **Examples:**
 The following example returns the hardness mode on bottom ThisBottomType of the manufacturing prismatic machining area CurrentPMA

 The next example sets the hardness mode on bottom of the manufacturing prismatic machining area CurrentPMA

 **Legal values**: BottomType can be
   
     **MfgHard**
     **MfgSoft**

 **Example:**
 The following example returns the number of Contour NumberOfContour of the manufacturing prismatic machining area CurrentPMA


 **Example:**
 The following example returns the number of Island NumberOfIsland of the manufacturing prismatic machining area CurrentPMA


 **Examples:**
 The following example returns the hardness mode on top ThisTopType of the manufacturing prismatic machining area CurrentPMA

 The next example sets the hardness mode on top of the manufacturing prismatic machining area CurrentPMA

 **Legal values**: TopType can be
   
     **MfgHard**
     **MfgSoft**

 **Examples:**
 The following example returns the feature type ThisType of the manufacturing prismatic machining area CurrentPMA

 The next example sets the feature type of the manufacturing prismatic machining area CurrentPMA

 **Legal values**: Type can be
   
     **MfgPocketType**
     **MfgContouringType**

 ## Methods   

   **Parameters:**

     iContourNumber
      The geometry index inside the collection.
   
     Must be between 1 and ContoursCount (see Properties).

 **Example:**
 The following example gets the side of the contour number iContourNumber of the manufacturing prismatic machining area CurrentPMA


   **Parameters:**

     iGeometryType
      **Legal values**: iGeometryType can be
   
     Contours  to get the aquisition mode of a guiding element
     Islands   to get the aquisition mode of an island  
(not allowed if Type == "MfgContouringType" or   
 if BottomType == "MfgSoft") (see Properties).

     iGeometryNumber
      The geometry index inside the collection.
   
     Must be 1 if Type == "MfgPocketType" (see Properties) and iGeometryType == "Contours".
     Must be between 1 and IslandsCount + 1 (or ContoursCount + 1) (see Properties).

 **Example:**
 The following example gets the aquisition mode of the contour number iGeometryNumber of the manufacturing prismatic machining area CurrentPMA

 **Legal values**: GetGeometriesAquisitionMode value can be
   
     0  by Edges
     1  by Belt of Faces
     2  by Boundary of Faces (Islands only)
     5  by Boundary of Faces (Contours only)

   **Parameters:**

     iContourNumber
      The geometry index inside the collection.
   
     Must be between 1 and ContoursCount (see Properties).

 **Example:**
 The following example returns the status of the contour number iContourNumber of the manufacturing prismatic machining area CurrentPMA

 **Legal values**: IsContourClosed value can be
   
     0 (means open contour)
     1 (means closed contour)

   **Parameters:**

     iGeometryType
      **Legal values**: iGeometryType can be
   
     RelimitingPlane  to remove the top plane   
     Parts            to remove the bottom
     Checks           to remove the check elements
     Contours         to remove the guiding elements
     Islands          to remove the islands

 **Example:**
 The following example removes the bottom of the manufacturing prismatic machining area CurrentPMA


   **Parameters:**

     iContourNumber
      The geometry index inside the collection.
   
     Must be between 1 and ContoursCount (see Properties).

     iSide
      **Legal values**: iSide can be
   
     Inside
     Outside

 **Example:**
 The following example sets the side of the closed contour number iContourNumber of the manufacturing prismatic machining area CurrentPMA


   **Parameters:**

     iContourNumber
      The geometry index inside the collection.
   
     Must be between 1 and ContoursCount (see Properties).

     iSide
      **Legal values**: iSide can be
   
     1
     2

 **Example:**
 The following example sets the side of the contour number iContourNumber of the manufacturing prismatic machining area CurrentPMA


   **Parameters:**

     iGeometryType
      **Legal values**: iGeometryType can be
   
     Contours  to set or to add a guiding element
     Islands   to set or to add an island  
(not allowed if Type == "MfgContouringType" or   
 if BottomType == "MfgSoft") (see Properties).

     iMode
      **Legal values**: iMode can be
   
     0  by Edges

     iGeometryNumber
      The geometry index inside the collection.
   
     Must be 1 if Type == "MfgPocketType" (see Properties) and iGeometryType == "Contours".
     Must be between 1 and IslandsCount + 1 (or ContoursCount + 1) (see Properties).

     iReference
      The geometry to be set.
 
     iProduct
      The product containing the geometry to be set. 
 
     iPosition
      0

 **Example:**
 The following example sets 3 Islands, linked to 2 circles and 3 lines, to the manufacturing prismatic machining area CurrentPMA


   **Parameters:**

     iGeometryType
    **Legal values**: iGeometryType can be
   
     RelimitingPlane  to set the top plane   
     Parts            to set the bottom
     Checks           to set a check element

     iReference
      The geometry to be set.
 
     iProduct
      The product containing the geometry to be set. 
 
     iPosition
      0

 **Example:**
 The following example sets the top plane Plane2 to the manufacturing prismatic machining area CurrentPMA


   **Parameters:**

     iContourNumber
      The geometry index inside the collection.
   
     Must be between 1 and ContoursCount (see Properties).

     iPoint
      A point near one of both limits of the contour.
   
     From this limit to the other one, the side of the contour is on the left.

 **Example:**
 The following example sets the side of the open contour number iContourNumber of the manufacturing prismatic machining area CurrentPMA


---
