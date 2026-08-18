# ManufacturingProgram (Object)

*** A ManufacturingProgram for a Manufacturing Document.***  

---

 ## Property Index
 
    [**Activities**](#Activities)
  Give the List of Activities linked to a Manufacturing Program.
 
    [**Comment**](#Comment)
  Return the Default Comment of a Manufacturing Program.

 ## Method Index
 
    [**AddGotoPoint**](#AddGotoPoint)
  Add a Goto Point Operation to a Manufacturing Program.
 
    [**AddGotoPointfromCoordinates**](#AddGotoPointfromCoordinates)
  Add a Goto Point Operation to a Manufacturing Program.
 
    [**AddPPInstruction**](#AddPPInstruction)
  Add a PP Instruction to a Manufacturing Program.
 
    [**AddRotabl**](#AddRotabl)
  Add a Table Head Rotation instruction to a Manufacturing Program.
 
    [**AddToolChange**](#AddToolChange)
  Add a Tool Change Operation to a Manufacturing Program.
 
    [**AddToolChangeMultipleFeeds**](#AddToolChangeMultipleFeeds)
  Add a Tool Change Operation to a Manufacturing Program.
 
    [**AppendOperation**](#AppendOperation)
  Create and Insert a Manufacturing Operation of a specified type to a Manufacturing Program.
 
    [**AssociateOutputCode**](#AssociateOutputCode)
   Method is used for associate APT file to V4 program
 iFileName = path for APT file.
 
    [**CompletewithPolarStrategy**](#CompletewithPolarStrategy)
  Complete a list of Operation in a Manufacturing Program in Polar Mode.
 
    [**CreateMOfromReport**](#CreateMOfromReport)
  Create a list of Operation in a Manufacturing Program, of a specified type.
 
    [**GetNCOutputFile**](#GetNCOutputFile)
  Get the output file (APT or ISO) associated to the program (if associated during computation).
 
    [**GetTableCurrentAbsolutePosition**](#GetTableCurrentAbsolutePosition)
  Get the current absolute position of the Machine Table.
 
    [**ImportNCOutputOnProgram**](#ImportNCOutputOnProgram)
   Import an NC File on a program.
 
    [**InsertOperation**](#InsertOperation)
  Insert an existing Manufacturing Operation to a Manufacturing Program.
 
    [**LockActivitesWithinProgram**](#LockActivitesWithinProgram)
   Method is used for Locking and Unloking all activity in program 
 Call on ManufacturingProgram on which Lock and Unlock want

    [**MoveOperation**](#MoveOperation)
  Move an existing Manufacturing Operation to a Manufacturing Program.
 
    [**OrderAndCreateMOfromReport**](#OrderAndCreateMOfromReport)
  Create a list of Operation in a Manufacturing Program, of a specified type.
 
    [**UnlockActivitesWithinProgram**](#UnlockActivitesWithinProgram)
 
 ## Properties   

 **Example:**
 The following example returns the list of Activities ActivitiesList linked to the manufacturing Program CurrentProgram


 **Example:**
 The following example return the comment ProgramComment of to the manufacturing Program CurrentProgram


 ## Methods   

 **Example:**
 The following example create, inserts and sequences in Program firstProgram a PTP point instruction GOTO1 to the Point wich alias isMyPoint


 **Example:**
 The following example create, inserts and sequences in Program firstProgram a PTP point instruction GOTO1 to the Point wich coordinates areX,Y,Z


 **Example:**
 The following example create, inserts and sequences in Program firstProgram a PP Instruction PPWORD1 with textPPWORD


 **Example:**
 The following example create, inserts and sequences in Program firstProgram a Rotabl ROTABL1 with argumentMODE and angleANGLE1


 **Example:**
 The following example create, inserts and sequences in firstProgram a Tool Change Instruction with specified toolMyTool of specified type ToolTypein specified catalogToolCatalog


 **Example:**
 The following example create, inserts and sequences in firstProgram a Tool Change Instruction with specified toolMyTool of specified type ToolTypein specified catalogToolCatalog


 **Example:**
 The following example creates, inserts and sequences in firstProgram the manufacturing operation 
 ManufacturingOperation of type : type


 **Example:**
 The following example complete in Program firstProgram a liste of Operation ListeMo with Reference Axis A and sens CLW


 **Example:**
 The following example create in Program firstProgram a liste of Operation ListeMo with type Drilling from a CATIAExpertReportSucceedCollection ReportSucceed. 


 **Example:**
 The following example gets in Program firstProgram the current Machine Table absolute position Angle from the Manufacturing activity reference iActivityRef


 **Example:**
 The following example imports in a Program firstProgram an NC File of type TYPE available in the file path PATH using the PP PPNAME if required.


 **Example:**
 The following example inserts in firstProgram the manufacturing operation 
 ExistingOperation after ReferenceOperation:


 **Example:**
 The following example moves in firstProgram the manufacturing operation 
 MovedOperation after the manufacturing operationExistingOperation:


 **Example:**
 The following example create in Program firstProgram a liste of Operation ListeMo with type Drilling from a CATIAExpertReportSucceedCollection ReportSucceed with Rotabl of Axis A and sens CLW. 
