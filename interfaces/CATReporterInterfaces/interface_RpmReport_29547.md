# RpmReport (Object)

*** ***  

---

 ## Method Index
 
    [**GenerateReport**](#GenerateReport)
  This method generates a report to an output file.

 ## Methods   

   **Parameters:**

     iXMLFileName
      XML file name for report definition.
 
     iReportFileName
      The file name to output the report to.
 
     iReportType
      The report type. The following list represents acceptable values:
      "Web Page (*.md)"
      "Text (*.txt)"
      "Text (Tab delimited) (*.txt)"
      "CSV (Comma delimited) (*.csv)"
      "XML (*.xml)"
      "Excel Workbook (*.xls)"
 
     iOutDTD
      If iReportType is an XML file, then a .dtd file name is needed. Else
   send in a null string.

---
