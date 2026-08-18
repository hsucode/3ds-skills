# OrderGenerator (Object)

 Interface representing Create Shop Order APIs which generates Shop Order Instance(SOI), 
 against user-given option(s).  

Following gvies the major-steps encountered in a single SOI generation
    1) Logs in and secures connection with DPE.
    2) Loads the specified job Node.
    3) Reslves the Work Instrucitons.
    4) Captures Images for activities
    5) Generates JobXML and Precedence XML
    6) Generates PackNGo data ( Lite or Full)
    7) Zips the SOI contents.
    8) FTPs the zipped file to FTP server 
    9) Updates the Release table.
   10) Disconnects from DPE.
 
 **Role**: Component that implement DNBIAOrderCreation is "OrderGenerator"

Do not extend this interface
 
 **Example** : Refer to **CreateShopOrder.CATScript** or **CreateSOI** CATScript
 at intel_a\VBScript\DPM_SOR---

 ## Method Index
 
    [**CreateShopOrder**](#CreateShopOrder)
  Create Shop Order method

    [**CreateShopOrder2**](#CreateShopOrder2)
  Create Shop Order using XML as SOI input.
 
    [**GetErrorDescription**](#GetErrorDescription)
  Get Error Description.
 
    [**set_DPELoginInfo**](#set_DPELoginInfo)
  Set DPE Login Information.
 
    [**set_Export3DXML**](#set_Export3DXML)
  Set Export 3D XML Flag.
 
    [**set_ExportImageCapture**](#set_ExportImageCapture)
  Set Export Image Capture Flag.
 
    [**set_ExportJobXML**](#set_ExportJobXML)
  Set Export Job XML Flag.
 
    [**set_ExportPrecXML**](#set_ExportPrecXML)
  Set Export Precedence XML Flag.
 
    [**set_FTP**](#set_FTP)
  Set FTP Flag.
 
    [**set_FTPServerInformation**](#set_FTPServerInformation)
  Set FTP Information.
 
    [**set_FilterInputString**](#set_FilterInputString)
   Specifies the filters to be applied while loading the project.
 
    [**set_GeneratePackNGo**](#set_GeneratePackNGo)
  Set Generate PackNGo Flag.
 
    [**set_GenerateSMGMappingXML**](#set_GenerateSMGMappingXML)
  Set Generate SMG Mapping XML Flag.
 
    [**set_GenerateSMGXML**](#set_GenerateSMGXML)
  Set Generate SMG XML Flag.
 
    [**set_GenerateSMGXmlExePath**](#set_GenerateSMGXmlExePath)
  Set Generate SMG XML EXE Path.
 
    [**set_LitePackNGo**](#set_LitePackNGo)
  Set Lite PackNGo Flag.
 
    [**set_LoadContext**](#set_LoadContext)
  Set Load Context Type.
 
    [**set_LoadPositions**](#set_LoadPositions)
  Set Load Positions Type.
 
    [**set_ManufacturingContext**](#set_ManufacturingContext)
  Set Manufacturing Context Flag.
 
    [**set_ProcessName**](#set_ProcessName)
  Set Process Name.
 
    [**set_RequestType**](#set_RequestType)
  Set Request Type.
 
    [**set_RequestedNodeDetails**](#set_RequestedNodeDetails)
  Set Requested Node Details.
 
    [**set_SetEncryptionMode**](#set_SetEncryptionMode)
  Set Encryption Mode.
 
    [**set_TransactionID**](#set_TransactionID)
  Set Transaction Type.
 
    [**set_UpdatereleaseTable**](#set_UpdatereleaseTable)
  Set Update Release Table Flag.
 
    [**set_Zip**](#set_Zip)
  Set Zip Flag.

 ## Methods   

   **Returns:** 
     SOI response, which in-turn can be obtained using 

   **Parameters:**

     iXMLInput
     XML input file path
  Sample schema: Refer intel_a\resources\xsd\DPM_SOR\CreateSOI.xsd
  Sample XML input: Refer intel_a\resources\xml\DPM_SOR\CreateSOI.xml

   **Parameters:**

     iErrorCode
     Create Shop Order API return code

   **Returns:** 
    oErrDescription  Create Shop Order API return code description

   **Parameters:**

     iDPELoginId
     E5 Login ID for authentication
 
     iDPEPassword
     E5 Password for authentication

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iftpHostName
     Service Host Name for transferering the data
 
     iftpLoginName
     Login Name for authentication to the Service Host Machine for transfering the data
 
     iftpPassword
     Password for the above login
 
     iftpOutputlocation
     Output Dir where to tranfer the data in the Machine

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

 Refer **DNBMHIInterfaces\PublicInterfaces\DNBIAMHILoadParameters.idl :: SetFilters** method for additional information

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     Path to the SMG Generator EXE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequestType
     Type Of Request
  
    Manufacturing
    Volumetric
    User 

   **Parameters:**

     iRequestType
     Type Of Request
  
    3DStates
    PublishedSimulation   

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iprocessName
     Process Name to be set for PackNGo CATProcess

   **Parameters:**

     iRequestType
     Type Of Request
  
    DPMSingleSOIGeneration
    DPMMultiSOIGeneration
    DPMMultiSOIGenerationAtCS

   **Parameters:**

     iProjID
      Object ID of the PPR Based Project
 
     iRequestedNodeID
      Object ID of the node selected from PPR Based Project
 
     iEffectivity
       
THIS PARAMETER HAS BEEN DEPRICATED FROM R17SP1 
  USE 

 method to set your filters

   **Parameters:**

     iEncryptmode
     Encryption to be done?(True\False) for encrypting the SOR Package data

   **Parameters:**

     iTransactionID
     Transaction ID

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

   **Parameters:**

     iRequired
     **Legal values:** TRUE/FALSE

---
