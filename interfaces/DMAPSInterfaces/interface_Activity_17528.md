# Activity (Object)

*** The object that represents an activity.***  

 It groups the most important methods related to an activity and enables to
 get the management interfaces (hierarchy management, control flow management, * ...).---

 ## Property Index
 
    [**AttrCount**](#AttrCount)
   This property returns the number of attributes of the current activity.
 
    [**BeginningDate**](#BeginningDate)
  This property returns the beginning date of the current activity.
 
    [**CalculatedBeginTime**](#CalculatedBeginTime)
  This property returns and calculated time cyle on the current activity.
 
    [**CalculatedCycleTime**](#CalculatedCycleTime)
  This property returns and sets the calculated time cyle on the current activity.
 
    [**ChildrenActivities**](#ChildrenActivities)
   This property returns the interface which manages the children hierarchy on the activity.
 
    [**CycleTime**](#CycleTime)
  This property returns and set the time cyle on the current activity.
 
    [**Description**](#Description)
  This property returns and set the description on the current activity.
 
    [**EndDate**](#EndDate)
  This property returns the end date of the current activity.
 
    [**Items**](#Items)
  This property returns the interface which manages the items or input products/components assigned to the current activity
 
    [**NextCFActivities**](#NextCFActivities)
   This property returns the interface which manages the downstream control flow hierarchy on the activity.
 
    [**NextPRFActivities**](#NextPRFActivities)
   This property returns the interface which manages the downstream product flow hierarchy on the activity.
 
    [**Outputs**](#Outputs)
  This property returns the interface which manages the output products/components of the current activity
 
    [**Parameters**](#Parameters)
  This property returns the interface which manages the knowlegde parameters of the activity.
 
    [**PossiblePrecedenceActivities**](#PossiblePrecedenceActivities)
  This property returns list of Possible Precedence Activities defined on Current Activity.
 
    [**PrecedenceActivities**](#PrecedenceActivities)
  This property returns list of Precedence Activities defined on Current Activity.
 
    [**PreviousCFActivities**](#PreviousCFActivities)
   This property returns the interface which manages the upstream control flow hierarchy on the activity.
 
    [**PreviousPRFActivities**](#PreviousPRFActivities)
   This property returns the interface which manages the upstream product flow hierarchy on the activity.
 
    [**ProcessID**](#ProcessID)
  This property returns process identifier on the current activity.
 
    [**Relations**](#Relations)
  This property returns the interface which manages the knowlegde relations of the activity.
 
    [**Resources**](#Resources)
  This property returns the interface which manages the resources hierarchy on the activity.
 
    [**Type**](#Type)
  This method returns the type of the current activity.

 ## Method Index
 
    [**AddActivityConstraint**](#AddActivityConstraint)
  Create a constraint between current activity and input activity 

    [**AddAttr**](#AddAttr)
  Adds attribute to an Activity.
 
    [**AttrName**](#AttrName)
  This method returns the name for the specified attribute.
 
    [**AttrValue**](#AttrValue)
  This method returns the value for the specified attribute.
 
    [**CreateChild**](#CreateChild)
  This method creates a new child activity of the requested type.
 
    [**CreateLink**](#CreateLink)
  This method creates a link from the current activity to another activity.
 
    [**GetActivityConstraints**](#GetActivityConstraints)
  Get List of constraint activities that exists on the current Activity 

    [**GetTechnologicalObject**](#GetTechnologicalObject)
  Returns the process's applicative data which type is the given parameter.
 
    [**IsSubTypeOf**](#IsSubTypeOf)
  This method allows to test the type of a specific activity.
 
    [**RemoveActivityConstraint**](#RemoveActivityConstraint)
  Remove a constraint between current activity and input activity 

    [**RemoveAttr**](#RemoveAttr)
  Removes attributes to an Activity type.
 
    [**RemoveLink**](#RemoveLink)
  This method removes a link existing on the current activity.
 
    [**SetProcessID**](#SetProcessID)
  Sets the process ID of the current activity

 ## Properties   

   **Returns:** 
    oNbAttr The number of attributes

   **Returns:** 
    oBegin The beginning date of the current activity

   **Returns:** 
    oCBT The calculated begin time of the current activity

   **Returns:** 
    oCCT The calculated time cycle of the current activity

   **Returns:** 
    oCT The time cycle of the current activity
 
   **Parameters:**

     iCT
    The specified time cycle of the current activity

   **Returns:** 
    oDescriptionBSTR The description of the current activity
 
   **Parameters:**

     iDescriptionBSTR
    The specified description of the current activity

   **Returns:** 
    oEnd The end date of the current activity. Till V5R13, this method is returning S_OK even if there is no good
 implementation. Starting from V5R14 this method will return E_NOIMPL. Hence all the scripts that use this method would have 
 to be updated to accomodate this change.

   **Parameters:**

     oActivities
    List of Activities that must precede the Current Activity

   **Parameters:**

     oActivities
    List of Activities that must precede the Current Activity

   **Parameters:**

     oProcessID
    The process ID of the current activity

   **Parameters:**

     oType
    The type of the current activity

 ## Methods   

   **Parameters:**

     iActivity
           Activity with which the constraint to be created.
 
     iConstraintType
           Type of the Constraint. It may be one of the following:
            Precedence_Constraint,
            Start_Constraint,
            End_Constraint,

   **Returns:** 
   	S_OK		On Success
	S_FALSE		If a constraint already exists.
	E_FAIL		If the constraint is NOT created.

   **Parameters:**

     iAttributeName
    	 Name of the attribute to add 
 
     AttrType
    	 Type of the attribute to add. It may be one of the following:
    Integer_Attribute or 0 for integer,
    Double_Attribute or 1 for double, or
    String_Attribute or 2 for string
 
     iAttributePromptName
    	 Prompt Name of the attribute to add 

   **Parameters:**

     iIndex
    The attribute index
 
     oName
    The attribute name

   **Parameters:**

     iIndex
    The attribute identifier

   **Returns:** 
    oAttVal The attribute value

   **Parameters:**

     iTypeOfChild
    The type of the child activity to create.
 
     oCreatedChild
    The new created child activity.

   **Parameters:**

     iSecondActivity
    The activity that will be linked to the current activity.

   **Parameters:**

     iConstraintType
           Type of the Constraints to be returned. It may be one of the following:
            Precedence_Constraint,
            Start_Constraint,
            End_Constraint,
            All_Constraints

   **Returns:** 
    oConstrtList ( Allocate the memory.If not, it allocates internally and you need to clean it after usage)	List of Activities with which the current activity has constraints 		

   **Returns:** 
    oConstraintTypeList (It is an optional output used only if user interested) ( Allocate the memory.If not, it allocates internally and you need to clean it after usage)
	List of constraint types for each actvity that exists in oConstrtList 		
	Current activity has a constraint with first activity in oConstrtList and its constraint type is mentioned in first field of oConstraintTypeList   

   **Parameters:**

     iApplicationType
      The type of applicative data searched.

   Example:  


   **Parameters:**

     iName
    The name of the type to test

   **Returns:** 
    oVal The logical value returned by the test

   **Parameters:**

     iActivity
           Activity with which the constraint to be removed.
 
     iConstraintType
           Type of the Constraint to be removed. It may be one of the following:
            Precedence_Constraint,
            Start_Constraint,
            End_Constraint,
            All_Constraints

   **Returns:** 
   	S_OK		On Success
	S_FALSE		If a constraint does not exists.
	E_FAIL		If the constraint can not be removed or the Function fails because of any reason.

   **Parameters:**

     iAttributeName
    	 Name of the attribute to remove 

   **Parameters:**

     iSecondActivity
    The activity on which the link will be removed.

   **Parameters:**

     iProcessID
      Input Process ID string
 
     iCheckUnique
      Option to enable uniqueness check

---
