# EHMInsertionActPlugMapViewData (Object)

*** Interface to access Plug Map view data associated to an Insertion activity.***  

 **Role**: Component that implement
 DNBIAEHMInsertionActPlugMapViewData is DNBEHMModel.

 When using DNBIAEHMInsertionActPlugMapViewData interface in C++, query  
 from interface DNBIEHMInsertionActivity.
   
When using from VB Script, use GetTechnologicalObject to get handle to interface.

PlugMap Data consists of 2 parts namely Connector data & inserted wires data.
   
To get data about inserted wires, first get the number of wires using method 
   
get_NumInsertedWires, then set index of wire using put_WireID and then access information about that wire.
   
Please note that default returned string for all PROPERTY of type CATBSTR is "UnSet".

 **Sample Code in VB Script is as given below**
   
'---- InsertionAct is activity for Plug Map view data.
   
Dim InsertionAct As Activity
   
Set InsertionAct = get activity DNBEHMInsertionAct.1
   
Set PlugMapData = InsertionAct.GetTechnologicalObject( "EHMInsertionActPlugMapViewData" )
   
Dim ConnectorName As String
   
ConnectorName = PlugMapData.ConnectorName 
   
Dim NumInsertedWires, ii As Integer
   
NumInsertedWires = PlugMapData.NumInsertedWires
   
Dim TerminationName, WireName, ContactName As String
   
For ii = 1 to NumInsertedWires
   
  PlugMapData.WireID = ii
   
  TerminationName = PlugMapData.TerminationName
   
  WireName = PlugMapData.WireName
   
Next

---

 ## Property Index
 
    [**ConnectorName**](#ConnectorName)
  Gets ConnectorName.
 
    [**ConnectorPartNumber**](#ConnectorPartNumber)
  Gets Connector Part Number.
 
    [**ConnectorRefDesignator**](#ConnectorRefDesignator)
  Gets Connector Reference Designator.
 
    [**ConnectorSubType**](#ConnectorSubType)
  Gets Connector Sub Type.
 
    [**ConnectorType**](#ConnectorType)
  Gets Connector Type.
 
    [**ContactElecBarrelDiameter**](#ContactElecBarrelDiameter)
  Gets Contact Elec Barrel Diameter.
 
    [**ContactName**](#ContactName)
  Gets Contact Name.
 
    [**ContactPartNumber**](#ContactPartNumber)
  Gets Contact Part Number.
 
    [**ContactRefDesignator**](#ContactRefDesignator)
  Gets Contact Reference Designator.
 
    [**ContactSubType**](#ContactSubType)
  Gets Contact Sub Type.
 
    [**ContactType**](#ContactType)
  Gets Contact Type.
 
    [**NumInsertedWires**](#NumInsertedWires)
  Gets the number of inserted wires.
 
    [**TerminationIDNumber**](#TerminationIDNumber)
  Gets Termination ID Number.
 
    [**TerminationName**](#TerminationName)
  Gets Termination Name.
 
    [**TerminationNumber**](#TerminationNumber)
  Gets Termination Number.
 
    [**TerminationRefDesignator**](#TerminationRefDesignator)
  Gets Termination Reference Designator.
 
    [**TerminationSubType**](#TerminationSubType)
  Gets Termination Sub Type.
 
    [**TerminationType**](#TerminationType)
  Gets Termination Type.
 
    [**WireColor**](#WireColor)
  Gets Wire Color.
 
    [**WireDiameter**](#WireDiameter)
  Gets Wire Diameter.
 
    [**WireID**](#WireID)
  Sets the index of wire.
 
    [**WireLength**](#WireLength)
  Gets Wire Length.
 
    [**WireName**](#WireName)
  Gets Wire Name.
 
    [**WirePartNumber**](#WirePartNumber)
  Gets Wire Part Number.
 
    [**WireRefDesignator**](#WireRefDesignator)
  Gets Wire Reference Designator.
 
    [**WireSeparationCode**](#WireSeparationCode)
  Gets Wire Separation Code.
 
    [**WireSignalID**](#WireSignalID)
  Gets Wire Signal ID.
 
    [**WireSubType**](#WireSubType)
  Gets Wire Sub Type.
 
    [**WireType**](#WireType)
  Gets Wire Type.

 ## Properties   

   **Parameters:**

     oConnectorName
        the Connector Name.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oConnectorPartNumber
        the Connector Part Number.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oConnectorRefDesignator
        the Connector Reference Designator.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oConnectorSubType
        the Connector Sub Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oConnectorType
        the Connector Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oContactElecBarrelDiameter
        the Contact Elec Barrel Diameter.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oContactName
        the Contact Name.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oContactPartNumber
        the Contact Part Number.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oContactRefDesignator
        the Contact Ref Designator.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oContactSubType
        the Contact Sub Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oContactType
        the Contact Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     NumInsertedWires
        the number of inserted wires.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the wire ID is set successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oTerminationIDNumber.
        the Termination ID Number

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oTerminationName
        the Termination Name.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oTerminationNumber
        the Termination Number.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oTerminationRefDesignator
        the Termination Ref Designator.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oTerminationSubType
        the Termination Sub Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oTerminationType
        the Termination Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireColor
        the Wire Color.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireDiameter
        the Wire Diameter.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     iWireID
        Index of wire between 1 & NumInsertedWires associated to an Insertion Activity.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the wire ID is set successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireLength
        the Wire Length.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireName
        the Wire Name.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWirePartNumber
        the Wire Part Number.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireRefDesignator
        the Wire Ref Designator.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireSeparationCode
        the Wire Separation Code.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireSignalID
        the Wire Signal ID.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireSubType
        the Wire Sub Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

   **Parameters:**

     oWireType
        the Wire Type.

   **Returns:** 
                            An HRESULT
   **Legal values**:
   
   - S_OK if the Property is returned successfully. 
   - E_FAIL otherwise .

---
