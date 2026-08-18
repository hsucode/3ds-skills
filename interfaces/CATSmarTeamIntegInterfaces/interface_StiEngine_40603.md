# StiEngine (Object)

*** Represents the SmarTeam Integration Engine, that is to say the entry point to the CATIA/SmarTeam Integration.***  

It allows end user to realize the following operations (also called StiEngine methods): connection and disconnection
 to SmarTeam Integration, creation of SmarTeam Integration Objects (StiDBItem) and management of their lifecycle
 (Save, Check In, Check Out, Release, New Release, ...).
   
Note that all operations performed from this interface are the same as operations available and launched from the  
 SmarTeam menu in CATIA.
   
Warning: By Default, these operations launched from this interface are executed Without Panel.

   Example:  

 
   **See also:** 

---

 ## Property Index
 
    [**IntegrationType**](#IntegrationType)
  Returns the Engine Integration Type.
 
    [**UseGraphicalUI**](#UseGraphicalUI)
  Returns (gets) or sets the use of Graphical User Interface (GUI) in order to display or not panels.

 ## Method Index
 
    [**BuildDocDBItemFromSmarTeamID**](#BuildDocDBItemFromSmarTeamID)
  Copys the SmarTeam object -and its children- to default Work directory, opens it into CATIA session and returns the corresponding CATIAStiDBItem.
 
    [**BuildFileDBItemFromSmarTeamID**](#BuildFileDBItemFromSmarTeamID)
  Copys the SmarTeam object -and its children- to default Work directory and returns the corresponding CATIAStiDBItem, Without opening the file into CATIA session.
 
    [**Connect**](#Connect)
  Connects to SmarTeam Integration.
 
    [**Disconnect**](#Disconnect)
  Disconnects to SmarTeam Integration.
 
    [**GetSMARTEAMClassID**](#GetSMARTEAMClassID)
  Returns the Class Identifier of a SmarTeam Integration Object CATIAStiDBItem
 -at least saved in SmarTeam.
 
    [**GetSMARTEAMObjectID**](#GetSMARTEAMObjectID)
  Returns the Object Identifier of a SmarTeam Integration Object CATIAStiDBItem
 -at least saved in SmarTeam.
 
    [**GetStiDBItemFromAnyObject**](#GetStiDBItemFromAnyObject)
  Returns the SmarTeam Integration Object CATIAStiDBItem from an AnyObject object.
 
    [**GetStiDBItemFromCATBSTR**](#GetStiDBItemFromCATBSTR)
  Returns the SmarTeam Integration Object CATIAStiDBItem from a Full Path.
 
    [**GetTeamPDMURL**](#GetTeamPDMURL)
  Returns the Team PDM URL of a CATIAStiDBItem.
 
    [**IsConnected**](#IsConnected)
  Returns if end user Is Connected to SmarTeam Integration (True) or not (False).
 
    [**LifeCycleCheckIn**](#LifeCycleCheckIn)
  Checks the CATIAStiDBItem Into SmarTeam Check-In Vault.
 
    [**LifeCycleCheckOut**](#LifeCycleCheckOut)
  Checks Out Without Propagation the CATIAStiDBItem in SmarTeam.
 
    [**LifeCycleCheckOutPropagated**](#LifeCycleCheckOutPropagated)
  Checks Out With Propagation the CATIAStiDBItem in SMARTEAM.
 
    [**LifeCycleNewRelease**](#LifeCycleNewRelease)
  Enables a New Release Without Propagation for the CATIAStiDBItem in SmarTeam.
 
    [**LifeCycleNewReleasePropagated**](#LifeCycleNewReleasePropagated)
  Enables a NewRelease action With Propagation for the CATIAStiDBItem in SmarTeam.
 
    [**LifeCycleRelease**](#LifeCycleRelease)
  Releases the CATIAStiDBItem in SmarTeam Release Vault.
 
    [**LifeCycleUndoCheckOut**](#LifeCycleUndoCheckOut)
  Cancels Check-Out operation on the CATIAStiDBItem in SmarTeam.
 
    [**RefreshInfo**](#RefreshInfo)
  Refreshes Information concerning all CATIA Documents in session.
 
    [**Save**](#Save)
  Saves the CATIAStiDBItem in SmarTeam.

 ## Properties   

 ## Methods   

   **Parameters:**

     iobjectId
    This input corresponds to the Object ID of the required SmarTeam object.
 
     iclassId
    This input corresponds to the Class ID of the required SmarTeam object.

   **Returns:** 
    This output corresponds to the retrieved CATIAStiDBItem.

   Example:  


   **Parameters:**

     iobjectId
    This input corresponds to the Object ID of the required SmarTeam object.
 
     iclassId
    This input corresponds to the Class ID of the required SmarTeam object.

   **Returns:** 
    This output corresponds to the retrieved CATIAStiDBItem.

   Example:  


   **Parameters:**

     iUserLogin
    This input corresponds to the Login name of the end user, who wants to connect to SmarTeam Integration.
 
     iUserPassword
    This input corresponds to the associated Password of this end user.

Note that when 'iUserLogin' is EMPTY, the 'SmarTeam User Login' panel is displayed and the end user has to login himself.
 Note that 'iUserPassword' is taken into account if and only if 'iUserLogin' is NOT empty.

   Example:  


 ************ Connection Without 'iUserLogin' & 'iUserPassword' ************
   
The following example connects end user to SmarTeam database on stiEngine oStiEngine With 'SmarTeam User Login' panel.
 The end user will have to type his Login and his Password in the dedicated panel.
 Note that if the User Login and his Password are specified, the 'SmarTeam User Login' panel will NOT be displayed.
 If the end user only specifies his Login or if User Login and/or Password are NOT correct, the connection failed. 
 In these cases, the 'SmarTeam User Login' panel will NOT be displayed.


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem.    

   **Returns:** 
    This output corresponds to the retrieved Class Identifier of the CATIAStiDBItem.

   Example:  


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem.

   **Returns:** 
    This output corresponds to the retrieved Object Identifier of the CATIAStiDBItem.

   Example:  


   **Parameters:**

     iAnyObject
    This input corresponds to a CATIA V5 Object. It must be a Document, a Product, a Part or a DrawingSheet.

   **Returns:** 
    This output corresponds to the retrieved CATIAStiDBItem.

   Example:  


   **See also:** 
   CATIAStiDBItem

   **Parameters:**

     iFullPath
    This input corresponds to the Full Path of the object to retrieve.

   **Returns:** 
    This output corresponds to the retrieved CATIAStiDBItem.

   Example:  


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem.

   **Returns:** 
    This output corresponds to the retrieved Team PDM URL of the CATIAStiDBItem.

   Example:  


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to Check-In.

   Example:  


 ************ LifeCycleCheckIn Without GUI ************
   
The following example checks the current activated document -associated to the CATIAStiDBItem oStiDBItem and
 already saved in SmarTeam- into the vault.


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to Check-Out.

   Example:  


 ************  LifeCycleCheckOut Without GUI ************
   
The following example Checks Out from the vault the current activated document -associated to the StiDBItem oStiDBItem.


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to be Checked-Out.

   Example:  


 ************  LifeCycleCheckOutPropagated Without GUI ************
   
The following example Checks Out from the vault the current activated document -associated to the StiDBItem oStiDBItem
 AND its children.


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to New Release.

   Example:  

 
 ************  LifeCycleNewRelease Without GUI ************
   
The following example makes a new copy of a Released document associated to the CATIAStiDBItem oStiDBItem
 that was moved into the Released vault. The resulting document is a new revision of the source document. 


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to be New Released.

   Example:  


 ************ LifeCycleNewReleasePropagated Without GUI ************
   
The following example makes a new copy of a Released document associated to the CATIAStiDBItem oStiDBItem and of its children.
 This document was previously saved into the Released vault. The resulting document is a new revision of the source document. 


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to Released.

   Example:  


 ************ LifeCycleRelease Without GUI ************
   
The following example moves the current activated document -associated to the CATIAStiDBItem oStiDBItem and
 already saved in SmarTeam -into the Released vault.


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to be Undo Checked-Out.

   Example:  


 ************  LifeCycleUndoCheckOut Without GUI ************
   
The following example cancels the Check-Out of the document associated to the CATIAStiDBItem oStiDBItem 
 in the previous latest state (Checked-In or Released).
   
By default, the Undo Check-Out operation is not propagated, i.e. available only for the current CATIAStiDBItem.


   **Parameters:**

     iStiDBItem
    This input corresponds to the CATIAStiDBItem to save.

   Example:  


 ************ Save Without GUI ************
   
By Default, the SmarTeam Integration Object (and its children) is(are) saved in the current Work -if NOT already saved on disc, 
 NOT linked With any Project and NOT Added to Desktop.
   
The following example saves in SmarTeam the CATIAStiDBItem oStiDBItem Without GUI.


---
