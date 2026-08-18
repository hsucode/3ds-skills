# ManufacturingActivity (Object)

 ManufacturingActivity defines a set of methods and mainly adds some specific 
 methods and services in Manufacturing on ProcessPlan Activities.  

 Some methods have to be used carefully, they can have no meanly on a specific 
 Activity. This methods allows to support operation from other domain either then 
 Manufacturing.---

 ## Property Index
 
    [**Active**](#Active)
  Returns the activation state of the activity.
 
    [**MachinableFeature**](#MachinableFeature)
  Retrieve the machinable area of a Manufacturing Activity.
 
    [**MachiningTime**](#MachiningTime)
  Retreive the milling time of a Manufacturing Activity.
 
    [**NumberOfFeedrateAttributes**](#NumberOfFeedrateAttributes)
  This property returns the number of Feedrate attributes of a Manufacturing Activity.
 
    [**NumberOfGeomAttributes**](#NumberOfGeomAttributes)
  This property returns the number of Geometry attributes of a Manufacturing Activity.
 
    [**NumberOfStrategyAttributes**](#NumberOfStrategyAttributes)
  This property returns the number of Strategy attributes of a Manufacturing Activity.
 
    [**Precedences**](#Precedences)
  This property returns the interface which manages 
 the precedences on the operation.
 
    [**Representation**](#Representation)
  This property returns the path of the representation file for a manufacturing Activity.
 
    [**Tool**](#Tool)
  Retreive the Tool of a Manufacturing Activity.
 
    [**ToolAssembly**](#ToolAssembly)
  Retreive the ToolAssembly of a Manufacturing Activity.
 
    [**TotalTime**](#TotalTime)
  Retreive the total Time of a Manufacturing Activity.
 
    [**VideoResult**](#VideoResult)
  Retreive the video result path of a Manufacturing Activity.

 ## Method Index
 
    [**GetAttribute**](#GetAttribute)
  Retreive the Attribute of a Manufacturing Activity.
 
    [**GetAttributeNLSName**](#GetAttributeNLSName)
  Retrieve the NLS name from the attribute name of a Manufacturing Activity.
 
    [**GetListOfFeedrateAttributes**](#GetListOfFeedrateAttributes)
  Retrieve the list of Feedrate attributes of a Manufacturing Activity.
 
    [**GetListOfGeomAttributes**](#GetListOfGeomAttributes)
  Retrieve the list of Geometry attributes of a Manufacturing Activity.
 
    [**GetListOfStrategyAttributes**](#GetListOfStrategyAttributes)
  Retrieve the list of Strategy attributes of a Manufacturing Activity.
 
    [**GetMachiningDirection**](#GetMachiningDirection)
  Retreives the Machining Direction coordinates of a Manufacturing Operation.
 
    [**GetToolAxis**](#GetToolAxis)
  Retreives the ToolAxis coordinates of a Manufacturing Activity.
 
    [**SetMachiningDirection**](#SetMachiningDirection)
  Defines the Machining Direction coordinates of a Manufacturing Operation.
 
    [**SetToolAxis**](#SetToolAxis)
  Defines the ToolAxis coordinates of a Manufacturing Activity.

 ## Properties   

   **Returns:** 
    oActive   The activation state of the activity
 
 **Example:**
 The following example returns in bActive the activation state of
 the activity firstActivity:


 **Example:**
 The following example retrieves in theMAF the machinable area
 of the activity firstActivity.


 **Example:**
 The following example retreives in theMachiningTime the time when
 the tool meets the workpiece (in minutes).


 **Example:**
 The following example returns in precedences the interface  
 that manage the precedences for the myActivity Activity :


 **Example:**
 The following example retreives in CurTool the manufacturing tool 
 of Manufacturing Activity firstActivity


 **Example:**
 The following example retrieves in CurrAssembly the manufacturing tool assembly 
 of the manufacturing activity CurrActivity


 **Example:**
 The following example retreives in theTotalTime the total time
 of the activity firstActivity (in minutes).


 **Example:**
 The following example retreives in theVideoResult the video result
 of the activity firstActivity (in minutes).


 ## Methods   

 **Example:**
 The following example retreives in RapidFeed the attribute 
 MfgRapidFeed of Manufacturing Activity firstActivity


 **Example:**
 The following example retrieves in oListOfAttributes the list of feedrate 
 attributes of the Manufacturing Activity myActivity


 **Example:**
 The following example retrieves in oListOfAttributes the list of Geometry 
 attributes of the Manufacturing Activity myActivity


 **Example:**
 The following example retrieves in oListOfAttributes the list of Strategy 
 attributes of the Manufacturing Activity myActivity
