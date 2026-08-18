# ManufacturingMachiningAxis (Object)

*** ManufacturingMachiningAxis defines a set of methods to manage a Machining Axis System or an Origin.***  

---

 ## Property Index
 
    [**Origin**](#Origin)
  This property returns the interface which manages if 
 instruction os used as an Origin or as a Machining Axis System.
 
    [**OriginGroup**](#OriginGroup)
  This property returns the interface which determines the origin group
 of the instruction if used a an Origin.
 
    [**OriginNumber**](#OriginNumber)
  This property returns the interface which manages the origin number 
 of the instruction if used a an Origin.

 ## Method Index
 
    [**GetOriginPoint**](#GetOriginPoint)
  Gets the Origin of a Manufacturing Machining Axis System used as Origin.
 
    [**GetOriginXDirection**](#GetOriginXDirection)
  Gets the Origin X direction of a Manufacturing Machining Axis System used as Origin.
 
    [**GetOriginYDirection**](#GetOriginYDirection)
  Gets the Origin Y direction of a Manufacturing Machining Axis System used as Origin.
 
    [**GetOriginZDirection**](#GetOriginZDirection)
  Gets the Origin Z direction of a Manufacturing Machining Axis System used as Origin.
 
    [**SetOriginPoint**](#SetOriginPoint)
  Sets the Origin of a Manufacturing Machining Axis System used as Origin.
 
    [**SetOriginPointByCoordinates**](#SetOriginPointByCoordinates)
  Sets the Origin of a Manufacturing Machining Axis System used as Origin by coordinates.
 
    [**SetOriginXDirection**](#SetOriginXDirection)
  Sets the Origin X direction of a Manufacturing Machining Axis System used as Origin.
 
    [**SetOriginZDirection**](#SetOriginZDirection)
  Sets the Origin Z direction of a Manufacturing Machining Axis System used as Origin.
 
    [**SetPartAxisSystem**](#SetPartAxisSystem)
  Sets the Part Axis System of a Manufacturing Machining Axis System.

 ## Properties   

 **Example:**
 The following example returns in origin the attribute  
 to provide if instruction is used as a Machining Axis System or an Origin :


 **Example:**
 The following example set the Origin Group to 5.  


 **Example:**
 The following example set the Origin Number to 3.  


 ## Methods   

 **Example:**
 The following example gets MfgAxisSystem with PointOrigin as an Origin Point 
 and with ProductOrigin a belonging product.


 **Example:**
 The following example gets MfgAxisSystem with origin X direction
 in DblMathDirection.


 **Example:**
 The following example gets MfgAxisSystem with origin Y direction
 in DblMathDirection.


 **Example:**
 The following example gets MfgAxisSystem with origin Z direction
 in DblMathDirection.


 **Example:**
 The following example sets MfgAxisSystem with PointOrigin as an Origin Point 
 and with ProductOrigin a belonging product.


 **Example:**
 The following example sets the Origin MfgAxisSystem at coordinates x,y,z.


 **Example:**
 The following example sets MfgAxisSystem with origin X direction
 in DblMathDirection.


 **Example:**
 The following example sets MfgAxisSystem with origin Y direction
 in DblMathDirection.


 **Example:**
 The following example sets MfgAxisSystem with PAS as a Part Axis 
 System and with ProductPAS a belonging product.


---
