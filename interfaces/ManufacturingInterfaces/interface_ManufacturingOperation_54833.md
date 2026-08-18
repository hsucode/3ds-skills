# ManufacturingOperation (Object)

*** ManufacturingOperation defines a set of methods.***  

---

 ## Property Index
 
    [**Comment**](#Comment)
  Return the Comment linked to a Manufacturing Operation.

 ## Method Index
 
    [**AddClearance**](#AddClearance)
  Add a 'clearance to a plane' path to a Manufacturing Operation.
 
    [**AddDistanceAlongAlineMotion**](#AddDistanceAlongAlineMotion)
  Add a path 'distance along a line' to a Manufacturing Operation.
 
    [**AddDistanceAlongAlineMotionFeed**](#AddDistanceAlongAlineMotionFeed)
  Add a path 'distance along a line' with Feedrate info to a Manufacturing Operation.
 
    [**AddDistanceAlongAxis**](#AddDistanceAlongAxis)
  Add a path 'distance along axis' to a Manufacturing Operation.
 
    [**AddDistanceAlongAxisFeed**](#AddDistanceAlongAxisFeed)
  Add a path 'distance along axis' with Feedrate info to a Manufacturing Operation.
 
    [**AddGotoHorizontal**](#AddGotoHorizontal)
  Add a path 'goto horizontal' to a Manufacturing Operation.
 
    [**AddMotionGoToAPoint**](#AddMotionGoToAPoint)
  Add a path 'goto a point' to a Manufacturing Operation.
 
    [**AddMotionGoToAPointFeed**](#AddMotionGoToAPointFeed)
  Add a path 'goto a point' with Feedrate info to a Manufacturing Operation.
 
    [**AddMotionToAPlane**](#AddMotionToAPlane)
  Add a path 'goto a plane with axial or perpendicular move' to a Manufacturing Operation.
 
    [**AddPPWords**](#AddPPWords)
  Add a path 'PP Words' to a Manufacturing Operation.
 
    [**GetAGeometricAttribute**](#GetAGeometricAttribute)
  Retrieve a Geometric Attribute of a Manufacturing Operation.
 
    [**GetAnAttribute**](#GetAnAttribute)
  Retrieve the Attribute of a Manufacturing Operation.
 
    [**GetFeature**](#GetFeature)
  Retrieve the Machinable Feature asociated to a Manufacturing Operation.
 
    [**GetFeedSpeedAutoUpdate**](#GetFeedSpeedAutoUpdate)
  Returns the Auto Update status for Feed Rate or Spindle Speed.
 
    [**GetListOfToolMotions**](#GetListOfToolMotions)
  Give a list of Manufacturing ToolMotion contained by  a sequential operation.
 
    [**GetManufacturingFeature**](#GetManufacturingFeature)
  Retrieve the Manufacturing Feature asociated to a Manufacturing Operation.
 
    [**GetMfgAparamTopPln**](#GetMfgAparamTopPln)
  Retrieve the Equation of the Top Plane of a Pocket Operation.
 
    [**GetMfgAxialFeatureDiameter**](#GetMfgAxialFeatureDiameter)
  Retrieve the diameter of an axial manufacturing feature.
 
    [**GetMfgBparamTopPln**](#GetMfgBparamTopPln)
  Retrieve the Equation of the Top Plane of a Pocket Operation.
 
    [**GetMfgCparamTopPln**](#GetMfgCparamTopPln)
  Retrieve the Equation of the Top Plane of a Pocket Operation.
 
    [**GetMfgDparamTopPln**](#GetMfgDparamTopPln)
  Retrieve the Equation of the Top Plane of a Pocket Operation.
 
    [**GetMfgFeaturePosition**](#GetMfgFeaturePosition)
  Retrieve the Coordinate of the Reference Point of a Drill Operation.
 
    [**GetMfgFeatureXPosition**](#GetMfgFeatureXPosition)
  Retrieve the Coordinate of the Reference Point of a Drill Operation.
 
    [**GetMfgFeatureYPosition**](#GetMfgFeatureYPosition)
  Retrieve the Coordinate of the Reference Point of a Drill Operation.
 
    [**GetMfgFeatureZPosition**](#GetMfgFeatureZPosition)
  Retrieve the Coordinate of the Reference Point of a Drill Operation.
 
    [**GetMfgTopPlane**](#GetMfgTopPlane)
  Retrieve the Equation of the Top Plane of a Pocket Operation.
 
    [**GetPattern**](#GetPattern)
  Retrieve the Machining Pattern asociated to a Manufacturing Operation.
 
    [**GetRadiusOnMacro**](#GetRadiusOnMacro)
  Retrieves radius attribute on the circular elementary macro motion on CIRCULAR MILLING
 or THREAD MILLING operations ONLY.
 
    [**GetRelimitingGeometry**](#GetRelimitingGeometry)
  Retrieves start / end  element on PROFILE CONTOURING operation ONLY.
 
    [**GetStartPointGeometry**](#GetStartPointGeometry)
  Retrieves geometry and offset of a start point on POCKETING operation ONLY.
 
    [**GetToolGage**](#GetToolGage)
  Retrieves the minimum tool cutting lentgh and the minimum tool gage length.
 
    [**GetTrajectoryEndPointCoord**](#GetTrajectoryEndPointCoord)
  Retrieve the Machining Operation's trajectory end point.
 
    [**GetTrajectoryStartPointCoord**](#GetTrajectoryStartPointCoord)
  Retrieve the Machining Operation's trajectory start point.
 
    [**ImportNCOutput**](#ImportNCOutput)
  Import an NC File.
 
    [**InsertToolMotion**](#InsertToolMotion)
  Create, given its type, a Manufacturing ToolMotion inside a sequential operation.
 
    [**IsGeometricallyAccessibleOnSetup**](#IsGeometricallyAccessibleOnSetup)
  Returns True if the Manufacturing Axial Operation is geometrically accessible on the given 
 Manufacturing Setup.
 
    [**LockActivty**](#LockActivty)
   Method is used for Locking and Unloking specific activity 
 Call on ManufacturingOperation

    [**RemoveRelimitingGeometry**](#RemoveRelimitingGeometry)
  Removes the geometry on relimiting element PROFILE CONTOURING operation ONLY.
 
    [**RemoveStartPointGeometry**](#RemoveStartPointGeometry)
  Removes the start point  element on POCKETING operation ONLY.
 
    [**SetFeature**](#SetFeature)
  Associate a Machinable Feature to a Manufacturing Operation.
 
    [**SetFeedSpeedAutoUpdate**](#SetFeedSpeedAutoUpdate)
  Set the Auto Update status for Feed Rate or Spindle Speed.
 
    [**SetFeedrateMagnitude**](#SetFeedrateMagnitude)
  Defines the magnitude of the feedrate values.
 
    [**SetGeometry**](#SetGeometry)
  Assigns geometry to a Manufacturing Operation.
 
    [**SetPattern**](#SetPattern)
  Associate a Machining Pattern to a Manufacturing Operation.
 
    [**SetRadiusOnMacro**](#SetRadiusOnMacro)
  Defines radius attribute on the circular elementary macro motion on CIRCULAR MILLING
 or THREAD MILLING operations ONLY.
 
    [**SetRelimitingGeometry**](#SetRelimitingGeometry)
  Defines start / end  element on PROFILE CONTOURING operation ONLY.
 
    [**SetSpindleMagnitude**](#SetSpindleMagnitude)
  Defines the magnitude of the spindle values.
 
    [**SetStartPointGeometry**](#SetStartPointGeometry)
  Defines the geometry and the offset of a start point on POCKETING operation ONLY.
 
    [**SetTool**](#SetTool)
  Assign an already created tool to a Manufacturing Operation.
 
    [**UnlockActivty**](#UnlockActivty)
 
 ## Properties   

 **Example:**
 The following example returns the Comment ThisComment linked to a manufacturing operation CurrentMo


 ## Methods   

 **Example:**
 The following example add a path (clerarance) on approach
 macro of operation 


 **Example:**
 The following example add a path (distance along a line) on the approach group of path of the Linking
 macro of operation 


   **Parameters:**

     iFeedrateType
      **Legal values**: iFeedrateType can be
   
     "None"		  
     "Machining"  
     "Approach"   
     "Retract"    
     "RAPID"    
     "Local"    

     iFeedrateValue
      feedrate Value in MKS units : m/s if linear feedrate, or m/turn if angular feedrate (take into account only if iFeedrateType = "Local")
 
 **Example:**
 The following example add a path (distance along a line) on the approach group of path of the Linking
 macro of operation 


 **Example:**
 The following example add a path (distance along axis) on the approach group of path of the Linking
 macro of operation 


   **Parameters:**

     iFeedrateType
      **Legal values**: iFeedrateType can be
   
     "None"		  
     "Machining"  
     "Approach"   
     "Retract"    
     "RAPID"    
     "Local"    

     iFeedrateValue
      feedrate Value in MKS units : m/s if linear feedrate, or m/turn if angular feedrate (take into account only if iFeedrateType = "Local")
 
 **Example:**
 The following example add a path (distance along axis) on the approach group of path of the Linking
 macro of operation 


 **Example:**
 The following example add a path (goto horizontal) on approach
 macro of operation 


 **Example:**
 The following example add a path (goto a point ) on approach
 macro of operation 


   **Parameters:**

     iFeedrateType
      **Legal values**: iFeedrateType can be
   
     "None"		  
     "Machining"  
     "Approach"   
     "Retract"    
     "RAPID"    
     "Local"    

     iFeedrateValue
      feedrate Value in MKS units : m/s if linear feedrate, or m/turn if angular feedrate (take into account only if iFeedrateType = "Local")
 
 **Example:**
 The following example add a path (goto a point ) on approach
 macro of operation 


 **Example:**
 The following example add a path (goto a plane with axial move ) on approach
 macro of operation 

 **Example:**
 The following example add a path (goto a plane with perpendicular move ) on approach
 macro of operation 


 **Example:**
 The following example add a path (PP Words) on the retract group of path of the Linking
 macro of operation 


 **Example:**
 The following example retrieves in Offset the attribute 
 OriginOffset of Manufacturing Operation firstOperation


 **Example:**
 The following example Retrieves in RapidFeed the attribute 
 MfgRapidFeed of Manufacturing Operation firstOperation


 **Example:**
 The following example Retrieves in firstOperation the machinable feature 
 Feature


   **Parameters:**

     iType
    Determines if the method works on Feed Rate or Spindle Speed   **Legal values**: iType can be
   
     - "FEEDRATE"		 
     - "SPINDLESPEED"  

   **Returns:** 
    oAutoUpdate   Auto update status  

		- **Example:**
		- The following example checks the status of AutoUpdate for Feed Rate
		- Dim isAutoUpdateEnabled As Boolean
		- isAutoUpdateEnabled = firstOperation.GetFeedSpeedAutoUpdate("FEEDRATE")

 **Example:**
 The following example Retrieves in firstOperation the manufacturing feature 
 Feature


 **Example:**
 The following example Retrieves in A,B,C,D the equation
 Ax + By + Cz + D = 0 of Manufacturing Pocket Operation firstOperation


 **Example:**
 The following example Retrieves in Diam the diameter
 of the axial manufacturing feature linked to the operation firstOperation


 **Example:**
 The following example Retrieves in A,B,C,D the equation
 Ax + By + Cz + D = 0 of Manufacturing Pocket Operation firstOperation


 **Example:**
 The following example Retrieves in A,B,C,D the equation
 Ax + By + Cz + D = 0 of Manufacturing Pocket Operation firstOperation


 **Example:**
 The following example Retrieves in A,B,C,D the equation
 Ax + By + Cz + D = 0 of Manufacturing Pocket Operation firstOperation


 **Example:**
 The following example Retrieves in X,Y,Z the coordinate
 (X,Y,Z) of the Reference Point of the Drill Operation firstOperation


 **Example:**
 The following example Retrieves in X,Y,Z the coordinate
 (X,Y,Z) of the Reference Point of the Drill Operation firstOperation


 **Example:**
 The following example Retrieves in X,Y,Z the coordinate
 (X,Y,Z) of the Reference Point of the Drill Operation firstOperation


 **Example:**
 The following example Retrieves in X,Y,Z the coordinate
 (X,Y,Z) of the Reference Point of the Drill Operation firstOperation


 **Example:**
 The following example Retrieves in A,B,C,D the equation
 Ax + By + Cz + D = 0 of Manufacturing Pocket Operation firstOperation


 **Example:**
 The following example Retrieves in firstOperation the machining pattern 
 Pattern


   **Parameters:**

     iMacroType
      **Legal values**: iMacroType can be:
   
     "Approach", to get the radius on the Approach Macro 
     "Retract", to get the radius on the Retract Macro 
     "ReturnInALevelApproach", to get the radius on the Return in a level Macro (Approach) 
     "ReturnInALevelRetract", to get the radius on the Return in a level Macro (Retract) 
     "ReturnBetweenLevelsApproach", to get the radius on the Return between levels Macro (Approach) 
     "ReturnBetweenLevelsRetract", to get the radius on the Return between levels Macro (Approach) 

     oRadius
      Radius value. (expressed in millimeters)
 
 **Example:**
 The following example retrieves the radius on the circular motion 
 of the retract macro on the Circular Milling operation CircularMilling1 


   **Parameters:**

     iGeometryType
      **Legal values**: iGeometryType can be:
   
	    "StartElement", to get the Start element on Profile Contouring 
     "EndElement", to get the End element on Profile Contouring 

     oReference
      The relimiting geometry.
 
     oProduct
      Product containing the relimiting geometry.
 
     oOffset
      Offset set on the relimiting geometry. (expressed in millimeters)
 
     oPosition
      Tool position set on the relimiting geometry.  

   **Legal values**: oPosition can be:
   
	    "IN"
	    "ON"
	    "OUT"

 **Example:**
 The following example gets the End relimiting element of the 
 Profile Contouring operation Contouring1 


   **Parameters:**

     oGeometryPosition
      **Legal values**: oGeometryPosition can be:
   
	    "Outside", if the start point is outside the pocket contour 
     "Inside", if the start point is inside the pocket contour 

     oReference
      The start point geometry.
 
     oProduct
      Product containing the start point geometry.
 
     oOffset
      Offset set on the start point. (expressed in millimeters)  

   Offset has a meaning only if oGeometryPosition value is "Outside".
 
 **Example:**
 The following example gets the Start point geometry on the Pocketing operation Pocketing1


 **Example:**
 The following example Retrieves in MinToolLength and MinToolGage the values
 of tool of Manufacturing Operation Operation


 **Example:**
 The following example Retrieves in oEndPoint the end point
 of the Machining Operation Operation


 **Example:**
 The following example Retrieves in oStartPoint the start point
 of the Machining Operation Operation


 **Example:**
 The following example imports after an operation Operation an NC File of type TYPE available in the file path PATH using the PP PPNAME if required.


   **Parameters:**

     iSetup
    The Manufacturing Setup gives the accessibility checking context :				 the part,the machine and the relative orientation of the part on the machine.
 
 **Example:**
 The following example checks the accessibility of firstOperation on firstSetup.


   **Parameters:**

     iGeometryType
      **Legal values**: iGeometryType can be:
   
	    "StartElement", to remove the Start element on Profile Contouring 
     "EndElement", to remove the End element on Profile Contouring 

 **Example:**
 The following example removes the End relimiting element of the 
 Profile Contouring operation Contouring1 


 **Example:**
 The following example removes the start point of the Pocketing operation Pocketing1


 **Example:**
 The following example associates in firstOperation the machinable feature 
 Feature


   **Parameters:**

     iType
    Determines if the method works on Feed Rate or Spindle Speed   **Legal values**: iType can be
   
     - "FEEDRATE"		 
     - "SPINDLESPEED"  

     iAutoUpdate
      Auto update status
   **Legal values**: iType can be
   
     - True	
     - False  

		  - **Example:**
	      - The following example enables AutoUpdate for Spindle Speed
       - firstOperation.SetFeedSpeedAutoUpdate("SPINDLESPEED", True)

   **Parameters:**

     iGeometryType
      Type of geometry to assign 
 List of valid iGeometryType:
		-	Parts
		-	Drives
		-	RoughStock
		-	PartBottom
		-	Checks
		-	GuidingCurves
		-	FirstGuideLine
		-	SecondGuideLine
		-	AuxGuidingCurves
		-	RelimitingFace
		-	RelimitingPlane
		-	FirstRelimitingElement
		-	SecondRelimitingElement
		-	EndingPoint
		-	StartingPoint
		-	Island
		-	SetupStocks
		-	SetupDesigns

     iReference
      Geometry to assign: it may be a feature (point, hole, ...) or a BREP feature.
 
     iProduct
      Product containing the geometry to assign. It must be the occurence of the product which owns the part containing the geometry.
   Also see method GetProductInstance of CATIAManufacturingSetup interface.
 
     iPosition
      Position of the geometry in the list (0 to append at the end of the list). 
 **Example:**
 The following example assigns the plane Plane.1 as bottom of
 operation  Pocketing1  of the Manufacturing Program Program1.
 The Product Product1 is associated to Manufacturing Setup  Setup1.
 This example is valid only if the Product owning the part which contains the plane has been associated to the Manufacturing Setup
 (if the CATPart containing the plane has been associated to the Manufacturing Setup). In other cases, the product must be retrieved differently.


 **Example:**
 The following example associates in firstOperation the machining pattern 
 Pattern


   **Parameters:**

     iMacroType
      **Legal values**: iMacroType can be:
   
     "Approach", to set the radius on the Approach Macro 
     "Retract", to set the radius on the Retract Macro 
     "ReturnInALevelApproach", to set the radius on the Return in a level Macro (Approach) 
     "ReturnInALevelRetract", to set the radius on the Return in a level Macro (Retract) 
     "ReturnBetweenLevelsApproach", to set the radius on the Return between levels Macro (Approach) 
     "ReturnBetweenLevelsRetract", to set the radius on the Return between levels Macro (Approach) 

     iRadius
      Radius value. (expressed in millimeters)
 
 **Example:**
 The following example sets a radius 5mm on the circular motion 
 of the retract macro on the Circular Milling operation CircularMilling1 


   **Parameters:**

     iGeometryType
      **Legal values**: iGeometryType can be:
   
	    "StartElement", to set the Start element on Profile Contouring 
     "EndElement", to set the End element on Profile Contouring 

     iReference
      Geometries to be set. It can be a list of curves or a single point. The curves must be adjacent.
 
     iProduct
      Product containing the geometry to be set.
 
     iOffset
      Offset to set on the relimiting geometry. (expressed in millimeters)
 
     iPosition
      Tool position to set on the relimiting geometry.  

   **Legal values**: iPosition can be:
   
	    "IN", to set the tool position IN 
	    "ON", to set the tool position ON 
	    "OUT", to set the tool position OUT 

 **Example:**
 The following example sets the Start relimiting element Curve1 
 on the Profile Contouring operation Contouring1


   **Parameters:**

     iGeometryPosition
      **Legal values**: iGeometryPosition can be:
   
	    "Outside", to set the Start point outside the pocket contour 
     "Inside", to set the Start point inside the pocket contour 

     iReference
      Geometry to be set. It can be a point.
 
     iProduct
      Product containing the geometry to be set.
 
     iOffset
      Offset set on the start point. (expressed in millimeters)  

   Offset is taken into account only if iGeometryPosition is set to "Outside".
 
 **Example:**
 The following example sets Point1 as Start point on the Pocketing operation Pocketing1


 **Example:**
 The following example assign a drill tool named D-9.7 on the
 operation  MO1 of the Manufacturing Program Program1
 A tool change with tool D-9.7 has already been created in the
 Manufacturing Program.
