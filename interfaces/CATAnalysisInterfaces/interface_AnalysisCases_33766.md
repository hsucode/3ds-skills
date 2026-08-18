# AnalysisCases (Object)

***   The collection of analysis case making an Analysis.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new case and adds it to the case collection.
 
    [**AddExistingCase**](#AddExistingCase)
  Adds an existing analysis case to the analysis cases collection.
 
    [**Item**](#Item)
  Returns a case using its index or its name from the case
 collection.
 
    [**NewCase**](#NewCase)
  Creates a new case and adds it to the case collection.
 
    [**Remove**](#Remove)
  Removes a case using its index or its name from the case collection.

 ## Methods   

   **Returns:** 
    The created case 
 **Example:**
 
 The following example creates a case NewCase 
 in the case collection of the ModelAnalysis Analysis model .


   **Parameters:**

     iCase
    The Existing Analysis Case.

 **Example:**
 
 This example adds ThisAnalysisCase in the analysisCases analysis cases collection. 


   **Parameters:**

     iIndex
      The index or the name of the case to retrieve from
   the collection of cases.
   As a numeric, this index is the rank of the case
   in the collection. The index of the first case in the collection is 1,
   and the index of the last case is Count.
   As a string, it is the name you assigned to the case using
   the 

 property. 
   **Returns:** 
    The retrieved case.
 **Example:**
 
 This example retrieves in  ThisCase the fifth case
 in the collection and in  ThatCase the case
 named "MyCase in the case collection of the AnalysisModel Analysis model.


   **Returns:** 
    The created case 
 **Example:**
 
 The following example creates a case NewCase 
 in the case collection of the ModelAnalysis Analysis model .


   **Parameters:**

     iIndex
      The index or the name of the case to retrieve from
   the collection of cases.
   As a numeric, this index is the rank of the case
   in the collection. The index of the first case in the collection is 1,
   and the index of the last case is Count.
   As a string, it is the name you assigned to the case using
   the 

 property.
 **Example:**
 
 This example removes the fifth case in the collection.


---
