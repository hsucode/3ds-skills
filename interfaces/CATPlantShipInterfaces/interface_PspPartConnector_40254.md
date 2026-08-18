# PspPartConnector (Object)

*** Represent the Part Connector  to manage the technological data on connectors.***  

 **Role**: To access the technological data on connectors.---

 ## Property Index
 
    [**AlignType**](#AlignType)
  Returns the alignment type for this connector.
 
    [**AttributeNames**](#AttributeNames)
  Returns or sets a list of attribute names associated with this connector.
 
    [**ClockType**](#ClockType)
  Returns the clocking type (how symmetric this end is) for this connector.
 
    [**FaceType**](#FaceType)
  Returns the face type (normal or "transparent" support) for this connector.

 ## Method Index
 
    [**GetAlignmentConnector**](#GetAlignmentConnector)
  Returns the Alignmnet connector.
 
    [**GetAlignmentDirection**](#GetAlignmentDirection)
  Retrieves the alignment direction outward normal to the face place position.
 
    [**GetConnectorMathPlane**](#GetConnectorMathPlane)
  Returns the 9 doubles values for plane  contains the connector position (plane origin), 
 alignment direction (plane z-axis), and the up direction (plane y-axis).
 
    [**GetDatumConnector**](#GetDatumConnector)
  Returns the Datum connector.
 
    [**GetFaceConnector**](#GetFaceConnector)
  Returns the face connector.
 
    [**GetOrientationConnector**](#GetOrientationConnector)
  Get Orientation connector.
 
    [**GetPosition**](#GetPosition)
  Returns the Position of the connector.
 
    [**GetUpDirection**](#GetUpDirection)
  Returns the UP direction of the connector.
 
    [**SetAlignmentConnector**](#SetAlignmentConnector)
  Sets the Face connector.
 
    [**SetDatumConnector**](#SetDatumConnector)
  Sets the Datum connector.
 
    [**SetFaceConnector**](#SetFaceConnector)
  Sets Face connector.
 
    [**SetOrientationConnector**](#SetOrientationConnector)
  Sets Face connector.

 ## Properties   

   **See also:** 
   
   Example:  


   **See also:** 
   
   Example:  


   **Parameters:**

     oFaceType
      The face type.

   **See also:** 
   
   Example:  


 ## Methods   

   **Parameters:**

     oCntr
      Alignment connector

   Example:  


   **Parameters:**

     iRelAxis
        the relative axis object (Nothing means relative to parent)
 
     oAlignmentDirection
      Three double values stand for X,Y,Z components of the alignment vector

   Example:  


   **Parameters:**

     iRelAxis
     The relative axis object (Nothing means relative to parent).  

   Example:  


   **Parameters:**

     oCntr
      Orientation connector

   Example:  


   **Parameters:**

     oCntr
      Face connector  

   Example:  


   **Parameters:**

     oCntr
      Orientation connector

   Example:  


   **Parameters:**

     iRelAxis
     The relative axis object (NULL means relative to parent).  
 
     oPosition
       X-Y-Z coordinates of the part connector
    Three double values stand for x,y,z coordinates

   Example:  


   **Parameters:**

     iRelAxis
     The relative axis object (Nothing means relative to parent).  
 
     oUpDirection
       The connector face plane.  

   Example:  


   **Parameters:**

     iAlignCntr
      Alignment connector
 
     ieAlignType
      Alignment connector Type

   Example:  


   **Parameters:**

     iDatumCntr
      Datum connector.

   Example:  


   **Parameters:**

     iFaceCntr
      Face connector
 
     ieFaceType
      Face connector Type

   Example:  


   **Parameters:**

     iOrientCntr
      Alignment connector
 
     ieOrientation
      Orientation connector Type

   Example:  


---
