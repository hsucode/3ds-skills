# ReportGenerationSheetSettingAtt (Object)

***   The interface to access a CATIAReportGenerationSheetSettingAtt.***  

---

 ## Property Index
 
    [**AllChecksReport**](#AllChecksReport)
  Returns or sets the AllChecksReport parameter.
 
    [**CheckReportHtml**](#CheckReportHtml)
  Returns or sets the CheckReportHtml parameter.
 
    [**DirectoryForInputXsl**](#DirectoryForInputXsl)
  Returns or sets the DirectoryForInputXsl parameter.
 
    [**ReportCheckAdvisor**](#ReportCheckAdvisor)
  Returns or sets the ReportCheckAdvisor parameter.
 
    [**ReportCheckExpert**](#ReportCheckExpert)
  Returns or sets the ReportCheckExpert parameter.
 
    [**ReportHtmlInCatiaSession**](#ReportHtmlInCatiaSession)
  Returns or sets the ReportHtmlInCatiaSession parameter.
 
    [**ReportObjectsInformation**](#ReportObjectsInformation)
  Returns or sets the ReportObjectsInformation parameter.
 
    [**ReportOutputDirectory**](#ReportOutputDirectory)
  Returns or sets the ReportOutputDirectory parameter.
 
    [**ReportParametersInformation**](#ReportParametersInformation)
  Returns or sets the ReportParametersInformation parameter.
 
    [**ReportPassedObjects**](#ReportPassedObjects)
  Returns or sets the ReportPassedObjects parameter.

 ## Method Index
 
    [**GetAllChecksReportInfo**](#GetAllChecksReportInfo)
   Retrieves environment informations for the AllChecksReport parameter.
 
    [**GetCheckReportHtmlInfo**](#GetCheckReportHtmlInfo)
   Retrieves environment informations for the CheckReportHtml parameter.
 
    [**GetDirectoryForInputXslInfo**](#GetDirectoryForInputXslInfo)
   Retrieves environment informations for the DirectoryForInputXsl parameter.
 
    [**GetReportCheckAdvisorInfo**](#GetReportCheckAdvisorInfo)
   Retrieves environment informations for the ReportCheckAdvisor parameter.
 
    [**GetReportCheckExpertInfo**](#GetReportCheckExpertInfo)
   Retrieves environment informations for the ReportCheckExpert parameter.
 
    [**GetReportHtmlInCatiaSessionInfo**](#GetReportHtmlInCatiaSessionInfo)
   Retrieves environment informations for the ReportHtmlInCatiaSession parameter.
 
    [**GetReportObjectsInformationInfo**](#GetReportObjectsInformationInfo)
   Retrieves environment informations for the ReportObjectsInformation parameter.
 
    [**GetReportOutputDirectoryInfo**](#GetReportOutputDirectoryInfo)
   Retrieves environment informations for the ReportOutputDirectory parameter.
 
    [**GetReportParametersInformationInfo**](#GetReportParametersInformationInfo)
   Retrieves environment informations for the ReportParametersInformation parameter.
 
    [**GetReportPassedObjectsInfo**](#GetReportPassedObjectsInfo)
   Retrieves environment informations for the ReportPassedObjects parameter.
 
    [**SetAllChecksReportLock**](#SetAllChecksReportLock)
  Locks or unlocks the AllChecksReport parameter.
 
    [**SetCheckReportHtmlLock**](#SetCheckReportHtmlLock)
  Locks or unlocks the CheckReportHtml parameter.
 
    [**SetDirectoryForInputXslLock**](#SetDirectoryForInputXslLock)
  Locks or unlocks the DirectoryForInputXsl parameter.
 
    [**SetReportCheckAdvisorLock**](#SetReportCheckAdvisorLock)
  Locks or unlocks the ReportCheckAdvisor parameter.
 
    [**SetReportCheckExpertLock**](#SetReportCheckExpertLock)
  Locks or unlocks the ReportCheckExpert parameter.
 
    [**SetReportHtmlInCatiaSessionLock**](#SetReportHtmlInCatiaSessionLock)
  Locks or unlocks the ReportHtmlInCatiaSession parameter.
 
    [**SetReportObjectsInformationLock**](#SetReportObjectsInformationLock)
  Locks or unlocks the ReportObjectsInformation parameter.
 
    [**SetReportOutputDirectoryLock**](#SetReportOutputDirectoryLock)
  Locks or unlocks the ReportOutputDirectory parameter.
 
    [**SetReportParametersInformationLock**](#SetReportParametersInformationLock)
  Locks or unlocks the ReportParametersInformation parameter.
 
    [**SetReportPassedObjectsLock**](#SetReportPassedObjectsLock)
  Locks or unlocks the ReportPassedObjects parameter.

 ## Properties   

   **Parameters:**

     oAllChecksReport
   	**Legal values**:
	  
0 :   report of only failed checks
 	  
1 :   report of all checks.

   **Parameters:**

     oCheckReportHtml
   	**Legal values**:
	  
0 :   to have check report in Xml
 	  
1 :   to have check report in Html.

   **Parameters:**

     oDirectoryForInputXsl
    Directory for the report file with Xml extension.

   **Parameters:**

     oReportCheckAdvisor
   	**Legal values**:
	  
0 :   not report of check Advisor
 	  
1 :   report of check Advisor.

   **Parameters:**

     oReportCheckExpert
   	**Legal values**:
	  
0 :   not report of check Advisor
 	  
1 :   report of check Advisor.

   **Parameters:**

     oReportHtmlInCatiaSession
   	**Legal values**:
	  
0 :   report Html outside CATIA session
 	  
1 :   report Html in CATIA session.

   **Parameters:**

     oReportObjectsInformation
   	**Legal values**:
	  
0 :   not report objects information
 	  
1 :   report objects information.

   **Parameters:**

     oReportOutputDirectory
    The output directory for report of checks expert and checks advisor.

   **Parameters:**

     oReportParametersInformation
   	**Legal values**:
	  
0 :   not check Advisor parameter information
 	  
1 :   check Advisor parameter information.

   **Parameters:**

     oReportPassedObjects
   	**Legal values**:
	  
0 :   not report passed objects
 	  
1 :   report passed objects.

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
