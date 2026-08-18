# Fastener (Object)

---

 ## Property Index
 
    [**Color**](#Color)
  Returns or sets the color of the fastener.
 
    [**ProcessType**](#ProcessType)
 Returns or sets the Process Type as a string.

 ## Method Index
 
    [**AllPartsLoaded**](#AllPartsLoaded)
  Gets the loading status of the joining parts of the fastener
 If all the joining parts  are loaded in the V5 session then it returns TRUE
 If no parts or some parts are loaded in the V5 session then it returns FALSE
 
 Return type : 1,0
 
 **Example:**
 
 Dim AllPartsLoaded
 AllPartsLoaded = MyFastener.
 
    [**GetDoubleUserAttribute**](#GetDoubleUserAttribute)
 Returns the value of user attribute whoes name matches the input
  
string.
 
    [**GetIntUserAttribute**](#GetIntUserAttribute)
  
    [**GetPart**](#GetPart)
  Returns the product at the specified index from list of parts joined by fastener.
 
    [**GetParts**](#GetParts)
  Returns the list of parts joined by fastener.
 
    [**GetProcess**](#GetProcess)
  Returns the activity, at the specified index, on which the fastener is assigned

    [**GetStringUserAttribute**](#GetStringUserAttribute)
 Returns the value of user attribute whoes name matches the input
  
string.
 
    [**NumberOfAssignedProcesses**](#NumberOfAssignedProcesses)
 Returns Number of processes assigned with the fastener

 **Example:**
 
 Dim Num
 Num = MyFastener.
 
    [**NumberOfJoiningParts**](#NumberOfJoiningParts)
  Returns the number of parts joined by fastener.
 
    [**RemoveFromPPR**](#RemoveFromPPR)
  Removes the fastener from the current session without deleting it in the Manufacturing HUB project.
 
    [**SetDoubleUserAttribute**](#SetDoubleUserAttribute)
 Set the value of user attribute whoes name matches the input
  
string.
 
    [**SetIntUserAttribute**](#SetIntUserAttribute)
  
    [**SetStringUserAttribute**](#SetStringUserAttribute)
 Set the value of user attribute whoes name matches the input
  
string.
 
    [**SetTextIDVisibility**](#SetTextIDVisibility)
 Sets the Hide/Show status of the text ID of the fastener in the 3D window
 
 Valid Param : 1,0
 
 **Example:**
 
 //to make the fastener id visible in 3D
 MyFastener.

 ## Properties   

 **Example:**
 
 This example sets the Color type of the fastener to red


 **Example:**
 
 This example gets the Process Type of the fastener


 ## Methods   

 **Example:**
 
 Dim AllPartsLoaded
 AllPartsLoaded = MyFastener.AllPartsLoaded  

   **Parameters:**

     iAttributeLabel
      The label of user attribute of double type

 **Example:**
 
 This example gets value of double user attribute "PLATE SIZE" on Process Engineer fastener


   **Parameters:**

     index
      Index should be greater than equal to 1.

 **Example:**
 
 This example gets the part at index 1


   **Parameters:**

     oListOfParts
      The list of parts

 **Example:**
 
 This example gets list of parts joined by fastener


   **Parameters:**

     index
      Index should be greater than equal to 1.

 **Example:**
 
 This example gets the activity at index 1


   **Parameters:**

     iAttributeLabel
      The label of user attribute of string type

 **Example:**
 
 This example gets value of string user attribute "PLATE NAME" on Process Engineer fastener


 **Example:**
 
 Dim Num
 Num = MyFastener.NumberOfAssignedProcesses  

   **Parameters:**

     oNumOfParts
      The number of parts

 **Example:**
 
 This example gets number of parts joined by fastener


   **Parameters:**

     in
    iForceRemoveIfAssigned   Valid Param : 
     1 :	for removing fastener from session even in case it is assigned to a process or resource. 
			The product/resource to fastener relation remains un-affected in PPRHUB.
     0 :	for NOT removing the fastener from session in case it is assigned to a process or resource.

     out
    eStatus   Status of remove call. See DNBPPRRemoveStatus definition above.
	* 
 
 **Example:**
 
 Dim RemoveStatus As EnumParam
 MyFastenerPPRServices.RemoveFromPPR 1, RemoveStatus
 MsgBox RemoveStatus

   **Parameters:**

     iAttributeLabel
      The label of user attribute of double type

 **Example:**
 
 This example gets value of double user attribute "PLATE SIZE" on Process Engineer fastener


   **Parameters:**

     iAttributeLabel
      The label of user attribute of string type

 **Example:**
 
 This example gets value of string user attribute "PLATE NAME" on Process Engineer fastener


 **Example:**
 
 //to make the fastener id visible in 3D
 MyFastener.SetIDVisibility(1)  
 //to make the fastener id hidden in 3D
 MyFastener.SetIDVisibility(0)  

---
