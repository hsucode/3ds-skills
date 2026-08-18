# GeneralStatisticsSettingAtt (Object)

*** Interface for General statistic Controler.***  

 **Role**: the General statistics controler is a generic interface
 for all the thematics. One should never use it as a statistics thematic.---

 ## Property Index
 
    [**Activation**](#Activation)
  Returns or sets the activation state of the statistics thematic.
 
    [**CPUS**](#CPUS)
  Returns or sets the state ot the cpu time field.
 
    [**CumulationMode**](#CumulationMode)
  Returns or sets the cumulation state of the statistics thematic.
 
    [**DateFormat**](#DateFormat)
  Returns or sets the state ot the date format field.
 
    [**ELPS**](#ELPS)
  Returns or sets the state ot the elapsed time field.
 
    [**HOST**](#HOST)
  Returns or sets the state ot the host name field.
 
    [**Output**](#Output)
  Returns or sets the output format of the statistics thematic.
 
    [**OutputFile**](#OutputFile)
  Returns or sets the path of the statistics thematic file.
 
    [**OutputFormat**](#OutputFormat)
  Returns or sets the state ot the output format field.
 
    [**RTIM**](#RTIM)
  Returns or sets the state ot the response time field.
 
    [**THEM**](#THEM)
  Returns or sets the state ot the thematic field.
 
    [**TIME**](#TIME)
  Returns or sets the state ot the time and date field.
 
    [**TimeUnit**](#TimeUnit)
  Returns or sets the state ot the time unit field.
 
    [**UPID**](#UPID)
  Returns or sets the state ot the user pid field.
 
    [**USER**](#USER)
  Returns or sets the state ot the user name field.

 ## Method Index
 
    [**GetFormatMode**](#GetFormatMode)
  Returns the format mode of the statistics thematic.
 
    [**GetThematicsParameterInfo**](#GetThematicsParameterInfo)
   Retrieves environment informations for the general statistics parameters.
 
    [**SetFormatMode**](#SetFormatMode)
  Sets the format mode of the statistics thematic.
 
    [**SetThematicsParameterLock**](#SetThematicsParameterLock)
  Locks or unlocks the general statistics parameters.

 ## Properties   

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     iDateFormat
   	**Legal values**:
	  
StandardDate :   default date format (Mon Jan 1 08:00.00 2000)
 	  
NumericalDate:   numerical date format(2000.001.08.00.00)
 	  
NumericalDateMilliecond:   numerical date format(2000.001.08.00.00.000)

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     oOutputType
   	**Legal values**:
	  
File   :	statistics are outputed in a file   
 	  
Console:   statistics are outputed on the console (if available)

   **Parameters:**

     iOutputFormat
   	**Legal values**:
	  
StandardOutput:   default format
 	  
NoThematics   :   the thematic name is not repeated on each line

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     iTimeUnit
   	**Legal values**:
	  
Second     :   durations are in seconds
 	  
Millisecond:   durations are in milliseconds

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

   **Parameters:**

     oStatus
   	**Legal values**:
	  
TRUE :   the field is activated
 	  
FALSE:   the field is not activated

 ## Methods   

   **Parameters:**

     oFormatMode
   	**Legal values**:
	  
TRUE :   the thematic output is formated (field="value").
 	  
FALSE:   the thematic output is not formated ("value").

   **Parameters:**

     iFormatMode
   	**Legal values**:
	  
TRUE :   the thematic output is formated (field="value").
 	  
FALSE:   the thematic output is not formated ("value").

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

---
