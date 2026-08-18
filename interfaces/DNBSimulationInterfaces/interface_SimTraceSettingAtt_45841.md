# SimTraceSettingAtt (Object)

***   Interface to handle parameters of Infrastructure-DELMIA Infrastructure-Simulation Trace Tools Options Tab page.***  

 **Role**: This interface is implemented by a component which 
 represents the controller of Simulation Trace Tools Options parameter settings.
 
 - Methods to set value of each parameter xxx
 - Methods to get value of each parameter xxx
 - Methods to get information on each parameter xxx
 - Methods to lock/unlock value of each parameter xxx
 
 Here is the list of parameters to use and their meaning:
 
 - **TracePointVisu**: defines the option for displaying the points within a simulation trace.
 - **TracePointColor**: defines the color to be used if displaying points within a simulation trace.
 - **TracePointSymbol**: defines the symbol to be used if displaying points within a simulation trace.
 - **TraceLineVisu**: defines the option for displaying the lines within a simulation trace.
 - **TraceLineColor**: defines the color to be used if displaying lines within a simulation trace.
 - **TraceLineType**: defines the line type to be used if displaying lines within a simulation trace.
 - **TraceLineThick**: defines the thickness to be used if displaying lines within a simulation trace.
 - **TraceAxisVisu**: defines the option for displaying the axis within a simulation trace.
 - **TraceAxisColor**: defines the color to be used if displaying axis within a simulation trace.
 - **TraceAxisType**: defines the line type to be used if displaying axis within a simulation trace.
 - **TraceAxisThick**: defines the thickness to be used if displaying axis within a simulation trace.
 - **TraceDeletePath**: defines the option for deleting the simulation trace when a new simulation is run.
 **TraceLegend**: defines the type of information to be displayed when a point/line/axis within a simulation trace is (pre)selected by the user.
  The values are in order:
  
  All Legend (not used).
  Name.
  X.
  Y.
  Z.
  Yaw.
  Pitch.
  Roll.
  Cycle Time.
  Show Legend.
  Always Visible (not used).

 ---

 ## Property Index
 
    [**TraceAxisColor**](#TraceAxisColor)
  Returns or sets the TraceAxisColor parameter.
 
    [**TraceAxisThick**](#TraceAxisThick)
  Returns or sets the TraceAxisThick parameter.
 
    [**TraceAxisType**](#TraceAxisType)
  Returns or sets the TraceAxisType parameter.
 
    [**TraceAxisVisu**](#TraceAxisVisu)
  Returns or sets the TraceAxisVisu parameter.
 
    [**TraceDeletePath**](#TraceDeletePath)
  Returns or sets the TraceDeletePath parameter.
 
    [**TraceLegend**](#TraceLegend)
  Returns or sets the TraceLegend parameter.
 
    [**TraceLineColor**](#TraceLineColor)
  Returns or sets the TraceLineColor parameter.
 
    [**TraceLineThick**](#TraceLineThick)
  Returns or sets the TraceLineThick parameter.
 
    [**TraceLineType**](#TraceLineType)
  Returns or sets the TraceLineType parameter.
 
    [**TraceLineVisu**](#TraceLineVisu)
  Returns or sets the TraceLineVisu parameter.
 
    [**TracePointColor**](#TracePointColor)
  Returns or sets the TracePointColor parameter.
 
    [**TracePointSymbol**](#TracePointSymbol)
  Returns or sets the TracePointSymbol parameter.
 
    [**TracePointVisu**](#TracePointVisu)
  Returns or sets the TracePointVisu parameter.

 ## Method Index
 
    [**GetTraceAxisColorInfo**](#GetTraceAxisColorInfo)
   Retrieves environment informations for the TraceAxisColor parameter.
 
    [**GetTraceAxisThickInfo**](#GetTraceAxisThickInfo)
   Retrieves environment informations for the TraceAxisThick parameter.
 
    [**GetTraceAxisTypeInfo**](#GetTraceAxisTypeInfo)
   Retrieves environment informations for the TraceAxisType parameter.
 
    [**GetTraceAxisVisuInfo**](#GetTraceAxisVisuInfo)
   Retrieves environment informations for the TraceAxisVisu parameter.
 
    [**GetTraceDeletePathInfo**](#GetTraceDeletePathInfo)
   Retrieves environment informations for the TraceDeletePath parameter.
 
    [**GetTraceLegendInfo**](#GetTraceLegendInfo)
   Retrieves environment informations for the TraceLegend parameter.
 
    [**GetTraceLineColorInfo**](#GetTraceLineColorInfo)
   Retrieves environment informations for the TraceLineColor parameter.
 
    [**GetTraceLineThickInfo**](#GetTraceLineThickInfo)
   Retrieves environment informations for the TraceLineThick parameter.
 
    [**GetTraceLineTypeInfo**](#GetTraceLineTypeInfo)
   Retrieves environment informations for the TraceLineType parameter.
 
    [**GetTraceLineVisuInfo**](#GetTraceLineVisuInfo)
   Retrieves environment informations for the TraceLineVisu parameter.
 
    [**GetTracePointColorInfo**](#GetTracePointColorInfo)
   Retrieves environment informations for the TracePointColor parameter.
 
    [**GetTracePointSymbolInfo**](#GetTracePointSymbolInfo)
   Retrieves environment informations for the TracePointSymbol parameter.
 
    [**GetTracePointVisuInfo**](#GetTracePointVisuInfo)
   Retrieves environment informations for the TracePointVisu parameter.
 
    [**SetTraceAxisColorLock**](#SetTraceAxisColorLock)
  Locks or unlocks the TraceAxisColor parameter.
 
    [**SetTraceAxisThickLock**](#SetTraceAxisThickLock)
  Locks or unlocks the TraceAxisThick parameter.
 
    [**SetTraceAxisTypeLock**](#SetTraceAxisTypeLock)
  Locks or unlocks the TraceAxisType parameter.
 
    [**SetTraceAxisVisuLock**](#SetTraceAxisVisuLock)
  Locks or unlocks the TraceAxisVisu parameter.
 
    [**SetTraceDeletePathLock**](#SetTraceDeletePathLock)
  Locks or unlocks the TraceDeletePath parameter.
 
    [**SetTraceLegendLock**](#SetTraceLegendLock)
  Locks or unlocks the TraceLegend parameter.
 
    [**SetTraceLineColorLock**](#SetTraceLineColorLock)
  Locks or unlocks the TraceLineColor parameter.
 
    [**SetTraceLineThickLock**](#SetTraceLineThickLock)
  Locks or unlocks the TraceLineThick parameter.
 
    [**SetTraceLineTypeLock**](#SetTraceLineTypeLock)
  Locks or unlocks the TraceLineType parameter.
 
    [**SetTraceLineVisuLock**](#SetTraceLineVisuLock)
  Locks or unlocks the TraceLineVisu parameter.
 
    [**SetTracePointColorLock**](#SetTracePointColorLock)
  Locks or unlocks the TracePointColor parameter.
 
    [**SetTracePointSymbolLock**](#SetTracePointSymbolLock)
  Locks or unlocks the TracePointSymbol parameter.
 
    [**SetTracePointVisuLock**](#SetTracePointVisuLock)
  Locks or unlocks the TracePointVisu parameter.

 ## Properties   

 ## Methods   

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
    
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

---
