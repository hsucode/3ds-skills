# RobotMotion (Object)

*** Represents a Robot Motion.***  

 **Role**: The interface is used to retrieve and set the motion attributes of a Robot Motion.
   
The following code snippet can be used to obtain the Robot Motion from a Operation aggreagted 
     under a Robot Task. 

   
The Robot Motion can also be obtained from an activity of the type RobotMotion.

""---

 ## Method Index
 
    [**GetAccuracyProfile**](#GetAccuracyProfile)
  Retrieves Accuracy profile.
 
    [**GetAuxillaryAxisHome**](#GetAuxillaryAxisHome)
  Retrieves the underlying Auxillary device Home.
 
    [**GetAuxillaryAxisValues**](#GetAuxillaryAxisValues)
  Retrieves the underlying Auxillary device Joint values.
 
    [**GetCartesianTarget**](#GetCartesianTarget)
  Retrieves the Robot Cartesian target.
 
    [**GetConfig**](#GetConfig)
  Retreives the Configuration.
 
    [**GetJointTarget**](#GetJointTarget)
  Retrieves the Robot Joint target.
 
    [**GetMotionProfile**](#GetMotionProfile)
  Retrieves Motion profile.
 
    [**GetMotionType**](#GetMotionType)
  Retrieves the type of Motion.
 
    [**GetObjectProfile**](#GetObjectProfile)
  Retrieves Object profile.
 
    [**GetOrientationMode**](#GetOrientationMode)
  Retrieves the TCP Orientation Mode.
 
    [**GetTagTarget**](#GetTagTarget)
  Retrieves the underlying Tag Target.
 
    [**GetTargetType**](#GetTargetType)
  Retrieves the Target Type.
 
    [**GetToolProfile**](#GetToolProfile)
  Retrieves tool profile.
 
    [**GetTurnNumbers**](#GetTurnNumbers)
  Retrieves the Turn Numbers(or Turn signs) of the robot motion.
 
    [**SetAccuracyProfile**](#SetAccuracyProfile)
  Sets the Accuracy profile.
 
    [**SetAuxillaryAxisHome**](#SetAuxillaryAxisHome)
  Sets the underlying Auxillary device Home.
 
    [**SetAuxillaryAxisValues**](#SetAuxillaryAxisValues)
  Sets the Auxillary device Joint values.
 
    [**SetCartesianTarget**](#SetCartesianTarget)
  Sets the Robot Cartesian target.
 
    [**SetConfig**](#SetConfig)
  Sets the Configuration for the robot motion.
 
    [**SetJointTarget**](#SetJointTarget)
  Sets the Robot Joint target.
 
    [**SetMotionProfile**](#SetMotionProfile)
  Sets the Motion profile.
 
    [**SetMotionType**](#SetMotionType)
  Sets the type of Motion.
 
    [**SetObjectProfile**](#SetObjectProfile)
  Sets the Object profile.
 
    [**SetOrientationMode**](#SetOrientationMode)
  Sets the TCP Orientation Mode.
 
    [**SetTagTarget**](#SetTagTarget)
  Sets the Robot Tag target.
 
    [**SetToolProfile**](#SetToolProfile)
  Sets the Tool profile.
 
    [**SetTurnNumbers**](#SetTurnNumbers)
  Sets Turn Numbers or Turn signs for the robot motion.

 ## Methods   

   **Parameters:**

     oAccuracyProfile
      The retrieved profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Accuracy Profile was successfully set.
     E_FAIL 
     The Accuracy Profile could not be set.

   **Example:**
   The following example retrieves the Accuracy Profile for the robot Accuracy.


   **Parameters:**

     iDevice
      The Auxillary Device.
 
     iAuxillaryAxis
      Name of the Auxillary Device.
 
     oHomeName
      Home name retrieved for the given Auxillary device.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The auxillary device target was successfully retrieved.
     E_FAIL 
     The auxillary device target could not be retrieved.

   **Example:**
   The following example retrives the home name correspoding to the target of the auxillary device 
       in a robot motion.


   **Parameters:**

     iDevice
         Auxillary device (Mechanism)
 
     iAuxillaryAxis
      Name of the auxillary device.    
 
     oAuxillaryAxisValues
      List of Joint values retrieved for the given Auxillary device.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The auxillary device target was successfully retrieved.
     E_FAIL 
     The auxillary device target could not be retrieved.

   **Example:**
   The following example sets the joint values correspoding to the target of the auxillary device 
       in a robot motion.


   **Parameters:**

     oCartesianTarget
      Cartesian Target(The Variant array containing the values in the sequence X,Y,Z,Yaw,Pitch,Roll)

   **Returns:** 
      
   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The cartesian target was successfully retrieved.
     E_FAIL 
     The cartesian target could not be retrieved.

   **Example:**
   The following example gets the cartesian target for a robot motion.


   **Parameters:**

     oConfigNumber
      The Config as a Number.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Configuration was successfully retreived.
     E_FAIL 
     The Configuration could not be retreived.

   **Example:**
   The following example retreives the Configuration for the robot motion.


   **Parameters:**

     oJointTarget
      The List of Joint DOF values.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The joint target was successfully retrieved.
     E_FAIL 
     The joint target could not be retrieved.

   **Example:**
   The following example retrieves the joint target of a robot motion.


   **Parameters:**

     oMotionProfile
      The retrieved profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Motion Profile was successfully retrieved.
     E_FAIL 
     The Motion Profile could not be retrieved.

   **Example:**
   The following example retrieves the Motion Profile for the robot motion.


   **Parameters:**

     index
      The Motion Type (JointMOVE = 0, LINEARMOVE = 1 , PREDEFINED = 2, CIRCULAR = 3, CIRCULARVIA = 4, SLEW = 5).   

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The motion type was successfully obtained from the robot motion.
     E_FAIL 
     The motion type could not be obtained.

   **Example:**
   The following example retrieves the  motion type for a robot motion.


   **Parameters:**

     oObjProfile
      The retrieved profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The object Profile was successfully retrieved.
     E_FAIL 
     The object Profile could not be retrieved.

   **Example:**
   The following example retrieves the object Profile for the robot motion.


   **Parameters:**

     index
      Orientation Mode (OneAxis   = 0, TwoAxis   = 1, ThreeAxis = 2, WristAxis = 3)

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Orientation Mode was successfully retrieved.
     E_FAIL 
     The Orientation Mode could not be retrieved.

   **Example:**
   The following example sets the orientation mode for the robot motion.


   **Parameters:**

     oTag
      The underlying Tag.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The tag target was successfully retrieved.
     E_FAIL 
     The tag target could not be retrieved.

   **Example:**
   The following example retrives the tag target for a robot motion.


   **Parameters:**

     index
      Type of the Target (Cartesian = 0, Joint = 1, Tag = 2, Home = 3). 

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The target type was successfully obtained from the robot motion.
     E_FAIL 
     The target type could not be obtained.

   **Example:**
   The following example retrieves the target type for a robot motion.


   **Parameters:**

     oToolProfile
      The retrieved tool profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Tool Profile was successfully retrieved.
     E_FAIL 
     The Tool Profile could not be retrieved.

   **Example:**
   The following example retrieves the Tool Profile for the robot motion.


   **Parameters:**

     oTurnNumbers
      The underlying List of TurnNumbers (or turn signs).

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The turn numbers were successfully obtained.
     E_FAIL 
     The turn numbers could not be obtained.

   **Example:**
   The following example retrives the turn numbers for a robot motion.


   **Parameters:**

     iAccuracyProfile
      The Accuracy profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Accuracy Profile was successfully set.
     E_FAIL 
     The Accuracy Profile could not be set.

   **Example:**
   The following example retrieves the Accuracy Profile for the robot Accuracy.


   **Parameters:**

     iDevice
      The Auxillary Device.
 
     iAuxillaryAxis
      Name of the Auxillary Device.
 
     iHomeName
      Home name set for the given Auxillary device.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The auxillary device target was successfully set.
     E_FAIL 
     The auxillary device target could not be set.

   **Example:**
   The following example sets the home name correspoding to the target of the auxillary device 
       in a robot motion.


   **Parameters:**

     iDevice
         Auxillary device (Mechanism)
 
     iAuxillaryAxis
      Name of the Auxillary Device.
 
     iAuxillaryAxisValues
      List of joint values of the device.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The auxillary device target was successfully set.
     E_FAIL 
     The auxillary device target could not be set.

   **Example:**
   The following example sets the joint values correspoding to the target of the auxillary device 
       in a robot motion.


   **Parameters:**

     iCartesianTarget
      Cartesian Target(The Variant array should contain the values in the sequence X,Y,Z,Yaw,Pitch,Roll)

   **Returns:** 
      
   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The cartesian target was successfully set.
     E_FAIL 
     The cartesian target could not be set.

   **Example:**
   The following example Sets the cartesian target for a robot motion.


   **Parameters:**

     iConfigNumber
      The Config as a Number.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Configuration was successfully set.
     E_FAIL 
     The Configuration could not be set.

   **Example:**
   The following example sets the configuration for the robot motion.


   **Parameters:**

     iJointTarget
      The List of Joint DOF values.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The joint target was successfully set.
     E_FAIL 
     The joint target could not be set.

   **Example:**
   The following example sets the joint target for a robot motion.


   **Parameters:**

     iMotionProfile
      The Motion profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Motion Profile was successfully set.
     E_FAIL 
     The Motion Profile could not be set.

   **Example:**
   The following example retrieves the Motion Profile for the robot motion.


   **Parameters:**

     index
      The Motion Type (JointMOVE = 0, LINEARMOVE = 1 , PREDEFINED = 2, CIRCULAR = 3, CIRCULARVIA = 4, SLEW = 5).           

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The motion type was successfully set to the robot motion.
     E_FAIL 
     The motion type could not be set.

   **Example:**
   The following example Sets the motion type for a robot motion.


   **Parameters:**

     iObjProfile
      The Object profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Object Profile was successfully set.
     E_FAIL 
     The Object Profile could not be set.

   **Example:**
   The following example retrieves the Object Profile for the robot Object.


   **Parameters:**

     index
      Orientation Mode (OneAxis   = 0, TwoAxis   = 1, ThreeAxis = 2, WristAxis = 3)

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Orientation Mode was successfully set.
     E_FAIL 
     The Orientation Mode could not be set.

   **Example:**
   The following example sets the orientation mode for the robot motion.


   **Parameters:**

     iTag
      The Tag to Set as the target.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The tag target was successfully set.
     E_FAIL 
     The tag target could not be set.

   **Example:**
   The following example sets the tag target for a robot motion.


   **Parameters:**

     iToolProfile
      The Tool  profile.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Tool Profile was successfully set.
     E_FAIL 
     The Tool Profile could not be set.

   **Example:**
   The following example retrieves the Tool Profile for the robot motion.


   **Parameters:**

     iTurnNumbers
      The List of Turn numbers (or turn signs) to be set.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The turn numbers were successfully set.
     E_FAIL 
     The turn numbers could not be set.

   **Example:**
   The following example sets the turn numbers for a robot motion.


---
