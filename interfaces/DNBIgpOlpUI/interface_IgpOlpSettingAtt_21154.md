# IgpOlpSettingAtt (Object)

*** Represents the Offline Programming setting controller object.***  

 **Role**: The Offline Programming setting controller object deals with the setting
 attributes displayed in the IGRIP/Offline Programming property page.
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click IGRIP
  - Right scroll to display the property pages titles until you get **Offline Programming**
  - Click **Offline Programming**
 
 The Offline Programming setting controller object can be retrieved as an item of the setting controller collection
 using its name "DNBIgpOlpAutoSettingCtrl" as follows:

""---

 ## Property Index
 
    [**Downloader**](#Downloader)
  Returns or sets value of OLP Translator parameter.
 
    [**DownloaderDir**](#DownloaderDir)
  Returns or sets value of OLP Translator Directory parameter.
 
    [**ExistingTaskTreatment**](#ExistingTaskTreatment)
  Returns or sets value of OLP Existing Task Treatment On Upload parameter.
 
    [**JavaClassPath**](#JavaClassPath)
  Returns or sets value of OLP Java Class Path parameter.
 
    [**JavaExe**](#JavaExe)
  Returns or sets value of OLP Java Executable parameter.
 
    [**NRLDir**](#NRLDir)
  Returns or sets value of NRL configuration file directory parameter.
 
    [**NRLTeachDialogDisplayMode**](#NRLTeachDialogDisplayMode)
  Returns or sets value of OLPNRLTeachDialogDisplay parameter.
 
    [**RobotProgramDir**](#RobotProgramDir)
  Returns or sets value of OLP Directory parameter.
 
    [**Uploader**](#Uploader)
  Returns or sets value of OLP Parser parameter.
 
    [**UploaderDir**](#UploaderDir)
  Returns or sets value of OLP Parser Directory parameter.
 
    [**XMLDir**](#XMLDir)
  Returns or sets value of OLP XML Directory parameter.
 
    [**XMLSchema**](#XMLSchema)
  Returns or sets value of OLP XML Schema parameter.

 ## Method Index
 
    [**GetDownloaderDirInfo**](#GetDownloaderDirInfo)
   Retrieves information about the OLP Translator Directory setting parameter.
 
    [**GetDownloaderInfo**](#GetDownloaderInfo)
   Retrieves information about the OLP Translator setting parameter.
 
    [**GetExistingTaskTreatmentInfo**](#GetExistingTaskTreatmentInfo)
   Retrieves information about the OLP Existing Task Treatment On Upload setting parameter.
 
    [**GetJavaClassPathInfo**](#GetJavaClassPathInfo)
   Retrieves information about the OLP Java Class Path setting parameter.
 
    [**GetJavaExeInfo**](#GetJavaExeInfo)
   Retrieves information about the OLP Java Executable setting parameter.
 
    [**GetNRLDirInfo**](#GetNRLDirInfo)
   Retrieves information about the NRL configuration file directory setting parameter.
 
    [**GetNRLTeachDialogDisplayModeInfo**](#GetNRLTeachDialogDisplayModeInfo)
   Retrieves information about the OLPNRLTeachDialogDisplay setting parameter.
 
    [**GetRobotProgramDirInfo**](#GetRobotProgramDirInfo)
   Retrieves information about the OLP Directory setting parameter.
 
    [**GetUploaderDirInfo**](#GetUploaderDirInfo)
   Retrieves information about the OLP Parser Directory setting parameter.
 
    [**GetUploaderInfo**](#GetUploaderInfo)
   Retrieves information about the OLP Parser setting parameter.
 
    [**GetXMLDirInfo**](#GetXMLDirInfo)
   Retrieves information about the OLP XML Directory setting parameter.
 
    [**GetXMLSchemaInfo**](#GetXMLSchemaInfo)
   Retrieves information about the OLP XML Schema setting parameter.
 
    [**SetDownloaderDirLock**](#SetDownloaderDirLock)
   Locks or unlocks the OLP Translator Directory setting parameter.
 
    [**SetDownloaderLock**](#SetDownloaderLock)
   Locks or unlocks the OLP Translator setting parameter.
 
    [**SetExistingTaskTreatmentLock**](#SetExistingTaskTreatmentLock)
   Locks or unlocks the OLP Existing Task Treatment On Upload parameter.
 
    [**SetJavaClassPathLock**](#SetJavaClassPathLock)
   Locks or unlocks the OLP Java Class Path parameter.
 
    [**SetJavaExeLock**](#SetJavaExeLock)
   Locks or unlocks the OLP Java Executable parameter.
 
    [**SetNRLDirLock**](#SetNRLDirLock)
   Locks or unlocks the NRL configuration file directory setting parameter.
 
    [**SetNRLTeachDialogDisplayModeLock**](#SetNRLTeachDialogDisplayModeLock)
   Locks or unlocks the OLPNRLTeachDialogDisplay parameter.
 
    [**SetRobotProgramDirLock**](#SetRobotProgramDirLock)
   Locks or unlocks the OLP Directory setting parameter.
 
    [**SetUploaderDirLock**](#SetUploaderDirLock)
   Locks or unlocks the OLP Parser Directory setting parameter.
 
    [**SetUploaderLock**](#SetUploaderLock)
   Locks or unlocks the OLP Parser setting parameter.
 
    [**SetXMLDirLock**](#SetXMLDirLock)
   Locks or unlocks the OLP XML Directory setting parameter.
 
    [**SetXMLSchemaLock**](#SetXMLSchemaLock)
   Locks or unlocks the OLP XML Schema setting parameter.

 ## Properties   

 ## Methods   
