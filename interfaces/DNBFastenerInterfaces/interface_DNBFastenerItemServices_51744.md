# DNBFastenerItemServices (Object)

---

 ## Method Index
 
    [**AssignFastenerToProcess**](#AssignFastenerToProcess)
  Assigns a specified DELMIAFastener to a specified Activity and return the status of the action.
 
    [**AssignFastenerToResource**](#AssignFastenerToResource)
  Assigns a specified DELMIAFastener to a specified Resource and return the status of the action.
 
    [**GetFasteners**](#GetFasteners)
  Gets all the Fasteners on the products.
 
    [**GetFastenersFromProcess**](#GetFastenersFromProcess)
  Gets all the DELMIAFasteners assigned to the Activity.
 
    [**GetFastenersFromResource**](#GetFastenersFromResource)
  Gets all the DELMIAFasteners assigned to the Resource.
 
    [**GetNumberOfFasteners**](#GetNumberOfFasteners)
  Gets the number of Fasteners on the products.
 
    [**RemoveFastenerFromProcess**](#RemoveFastenerFromProcess)
  Unassigns a specified DELMIAFastener from a specified Activity.
 
    [**RemoveFastenerFromResource**](#RemoveFastenerFromResource)
  Unassigns a specified DELMIAFastener from a specified Resource.

 ## Methods   

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 Dim AssignStatus As EnumParam
 myObject.AssignFastenerToProcess MyFastener,MyActivity,AssignStatus
 MsgBox AssignStatus

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 Dim AssignStatus As EnumParam
 myObject.AssignFastenerToResource MyFastener,MyResource,AssignStatus
 MsgBox AssignStatus

   **Parameters:**

     *bJoiningFasteners*
    Decides whether **only** the fastener joining the products will be returned(true) or all the fasteners
 on all the products(false)

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 Dim MyNum 
 MyNum = myObject.GetNumberOfFasteners (MyProductArray, false)
 Dim MyFastenerList() As AnyObject
 ReDim MyFastenerList(MyNum)
 myObject.GetFasteners MyProductList,false,MyFastenerList

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 Dim FastenerLot As FatenerSet
 myObject.GetFastenersFromProcess MyActivity,FastenerLot

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 Dim FastenerLot As FatenerSet
 myObject.GetFastenersFromProcess MyResource,FastenerLot

   **Parameters:**

     *bJoiningFasteners*
    Decides whether **only** the fastener joining the products will be returned(true) or all the fasteners
 on all the products(false)

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 Dim MyNum 
 MyNum = myObject.GetNumberOfFasteners (MyProductArray, false)

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 myObject.RemoveFastenerFromProcess MyFastener,MyActivity

 **Example:**
 
 Set myObject = CATIA.GetItem("DNBFastenerItemServices")
 myObject.RemoveFastenerFromResource MyFastener,MyResource

---
