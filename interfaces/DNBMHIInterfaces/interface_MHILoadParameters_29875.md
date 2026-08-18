# MHILoadParameters (Object)

 Interface representing a means to set information that is needed for
 the load and also to retrieve this information on the loaded document.  

 **Note:** All the IDs in the Get and Set methods defined in this
 inteface deal with Object ID (attribute name: oid), not the
 Object UUID (attribute name: objectuuid)

 Access to this interface is provided via DNBIAMHIOpenAccess and 
 DNBIAMHISaveAccess. Applications and CAA partners should **NOT** 
 implement this interface.---

 ## Method Index
 
    [**GetBranchIDs**](#GetBranchIDs)
  Gets the "subcompitem" IDs (oid) of the Branch.
 
    [**GetDetailingID**](#GetDetailingID)
   Gets the ID (oid) of the loaded detailing 

    [**GetProcessTreeID**](#GetProcessTreeID)
   Gets the "subcompitem" ID (oid) of the process tree selected for the load
 For the topmost node in the tree, since no "subcompitem" ID is available, 
 the "ergocompbase" ID is supplied as the BOM 

    [**GetProductBOMID**](#GetProductBOMID)
   Gets the "subcompitem" ID (oid) of the product BOM selected for the load
 For the topmost node in the tree, since no "subcompitem" ID is available, 
 the "ergocompbase" ID is supplied as the BOM 

    [**GetResourceTreeID**](#GetResourceTreeID)
   Gets the "subcompitem" ID (oid) of the resource tree selected for the load
 For the topmost node in the tree, since no "subcompitem" ID is available, 
 the "ergocompbase" ID is supplied as the BOM 

    [**GetSelectedObjectID**](#GetSelectedObjectID)
   Gets the "ergocompbase" ID (oid) of the selected object (object used to start the load)

    [**SetBranchIDs**](#SetBranchIDs)
  Sets the "subcompitem" IDs (oid) of the Branch.
 
    [**SetDetailingID**](#SetDetailingID)
   Sets the ID (oid) of detailing to be loaded

    [**SetFilters**](#SetFilters)
   Specifies the filters to be applied while loading the project.
 
    [**SetProcessTreeID**](#SetProcessTreeID)
   Sets the "subcompitem" ID (oid) of process tree selected for the load
 For the topmost node in the tree, since no "subcompitem" ID is available, 
 the "ergocompbase" ID has to be supplied

    [**SetProductBOMID**](#SetProductBOMID)
   Sets the "subcompitem" ID (oid) of product BOM selected for the load
 For the topmost node in the tree, since no "subcompitem" ID is available, 
 the "ergocompbase" ID has to be supplied

    [**SetResourceTreeID**](#SetResourceTreeID)
   Sets the "subcompitem" ID (oid) of resource tree selected for the load
 For the topmost node in the tree, since no "subcompitem" ID is available, 
 the "ergocompbase" ID has to be supplied

    [**SetSelectedObjectID**](#SetSelectedObjectID)
   Sets the "ergocompbase" ID (oid) of selected object (object use to start the load).

 ## Methods   

   **Parameters:**

     oListBranchIDs
    [out]   List of IDs of the Branch in the order mentioned above

   **Returns:** 
      `S_OK` in one/more IDs returned
   `S_FALSE` if empty output list

   **Parameters:**

     oDetailingID
    [inout]   ID of the loaded detailing

   **Returns:** 
      `S_OK` if non-empty string returned
   `S_FALSE` if empty string

   **Parameters:**

     oProcessTreeID
    [inout]   ID of the select process tree

   **Returns:** 
      `S_OK` if non-empty string returned
   `S_FALSE` if empty string

   **Parameters:**

     oProductBOMID
    [inout]   ID of the select product BOM

   **Returns:** 
      `S_OK` if non-empty string returned
   `S_FALSE` if empty string

   **Parameters:**

     oResourceTreeID
    [inout]   ID of the select resource tree

   **Returns:** 
      `S_OK` if non-empty string returned
   `S_FALSE` if empty string

   **Parameters:**

     oSelectedObjectID
    [inout]   ID of the selected object

   **Returns:** 
      `S_OK` if non-empty string returned
   `S_FALSE` if empty string

   **Parameters:**

     iListBranchIDs
    [in]   List of IDs of the Branch in the order mentioned above

   **Returns:** 
      `S_OK` in all cases

   **Parameters:**

     iDetailingID
    [in]   ID of the detailing

   **Returns:** 
      `S_OK` in all cases

   **Parameters:**

     iFilters
    [in]  ""

  **Note:** Instead of specifying plantype name, the object typename (e.g., "ergocompprocessdefault, 
  "ergocomporgprocess", etc) can also be supplied if filter is to be applicable to all plantypes
  **Note:** For the <Operator> tag, the following are the legal values
    **&nbsp&nbsp =  **
    **&nbsp&nbsp != **
    **&nbsp&nbsp  >  **
    **&nbsp&nbsp <= **
    **&nbsp&nbsp >= **
    **&nbsp&nbsp LIKE **
    **&nbsp&nbsp NOT LIKE **

   Example:  

   Example:  

   Example:  

   **Returns:** 
      `S_OK` if all OK
   `E_INVALIDARG` if incorrect input format

   **Parameters:**

     iProcessTreeID
    [in]   ID of the process tree

   **Returns:** 
      `S_OK` in all cases

   **Parameters:**

     iProductBOMID
    [in]   ID of the product BOM

   **Returns:** 
      `S_OK` in all cases

   **Parameters:**

     iResourceTreeID
    [in]   ID of the resource tree

   **Returns:** 
      `S_OK` in all cases

   **Parameters:**

     iSelectedObjectID
    [in]   ID of the selected object

   **Returns:** 
      `S_OK` in all cases

---
