# AnalysisPostManager (Object)

***   Interface to define the Post Processing Manager.***  

 **Role**: In the analysis document, an Post Processing is dedicated to
 Visualization and reporting.
 ---

 ## Method Index
 
    [**AddExistingCaseForReport**](#AddExistingCaseForReport)
  Adds an existing analysis case to manager.
 
    [**BuildReport**](#BuildReport)
  Extract the HTML Report.
 
    [**ExtractHTMLReport**](#ExtractHTMLReport)

 ## Methods   

   **Parameters:**

     iCase
    The Existing Analysis Case.

   **Parameters:**

     iFolder
     Folder to store the HTML file. 
     iTitle
      Title of the report. 
     iAddCreatedImages
    To add created images under analysis case in the report.  

   **Deprecated:** 
    V5R14 use BuildReport instead.
 Extract the HTML Report.
 The Report is defined related to Analysis cases, using AddExistingCaseForReport 
 and will be stored in a CATIA Folder.
 
   **Parameters:**

     iFolder
     Folder to store the HTML file. 
     iTitle
      Title of the report.

---
