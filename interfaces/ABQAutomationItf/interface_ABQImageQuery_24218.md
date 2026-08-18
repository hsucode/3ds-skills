# ABQImageQuery (Object)

***   Provides an image query object.***

 **Role:** Use to query result images for values on nodes / elements / groups.
 Image query can be done simultaneously for multiple images.
 User can call methods such as ExportImageData or ExportGroupImageData.
 Use following method to get an object of ABQImageQuery
 Dim abqCase As ABQAnalysisCase
 Dim ImageQuery As ABQImageQuery
 Set ImageQuery = abqCase.GetItem ("ABQVBImageQuery")---

 ## Method Index

    [**ExportGroupImageData**](#ExportGroupImageData)
  Method to export image data in text or excel format for a group.

    [**ExportImageData**](#ExportImageData)
  Method to export image data in text or excel format.

 ## Methods

 Method to export image data in text or excel format for a group.

 The data in a row will be in following order:
 Node / element id, X coordinate, Y coordinate, Z coordinate, value for image 1, value for image 2, ...

 File type will be identified using file extension.
 If file extension is 'xls' then it will be exported in excel otherwise
 the file type will be considered as text

   **Parameters:**

     iImagesList
             List of images to export

     iGroup
             CATIA group or display group to query image data

     iType
             Entity type to query.
          **Legal values**

              ABQ_NODE
              ABQ_ELEMENT

     iFile
             File path to export data.
 The following example exports image query data to specified file

 Method to export image data in text or excel format.

 The data in a row will be in following order:
 Node / element id, X coordinate, Y coordinate, Z coordinate, value for image 1, value for image 2, ...

 File type will be identified using file extension.
 If file extension is 'xls' then it will be exported in excel otherwise
 the file type will be considered as text

   **Parameters:**

     iImagesList
             List of images to export

     iListNumbers
             List of entity indices to export (node numbers or element numbers)

     iType
             Entity type to query.
          **Legal values**

              ABQ_NODE
              ABQ_ELEMENT

     iFile
             File path to export data
 The following example exports image query data to specified file
