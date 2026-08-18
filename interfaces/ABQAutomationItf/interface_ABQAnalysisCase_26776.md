# ABQAnalysisCase (Object)

***   Represents an Abaqus analysis case (ABQAnalysisCase) object.***

 **Role:** Access an Abaqus analysis case object or determine its properties. An ABQAnalysisCase object contains the collection of Abaqus steps ( ) and Abaqus jobs (
 ). An Abaqus analysis case object contains the data required to manage and run an Abaqus finite element analysis.

 ## Property Index

    [**DisplayGroups**](#DisplayGroups)
  Returns the Abaqus display groups associated with this analysis case.

    [**GlobalElemAssignment**](#GlobalElemAssignment)
  Returns the Global Element Assignement feature associated with this analysis case.

    [**Jobs**](#Jobs)
  Returns the Abaqus jobs associated with this analysis case.

    [**SolutionCase**](#SolutionCase)
  Returns the Abaqus solution case associated with this analysis case.

    [**Steps**](#Steps)
  Returns the Abaqus analysis steps associated with this analysis case.

 ## Properties

 Returns the Abaqus display groups associated with this analysis case.

   **Returns:**
    The collection of display groups. **Example:**

 The following example retrieves the Abaqus display group
 collection DisplayGroups in ListDisplayGroups.

 Returns the Global Element Assignement feature associated with this analysis case.

   **Returns:**
    The associated Global Element Assignement feature . **Example:**

 The following example retrieves the Global Element Assignement feature
 collection GlobalElemAssignment in oGlobalElementAssignment.

 Returns the Abaqus jobs associated with this analysis case.

   **Returns:**
    The collection of jobs.
 The following example retrieves the Abaqus job
 collection Jobs in ListJobs.

 Returns the Abaqus solution case associated with this analysis case.

   **Returns:**
    The associated Abaqus solution case. **Example:**

 The following example retrieves the Abaqus solution case
 collection SolutionCase in SolutionCase.

 Returns the Abaqus analysis steps associated with this analysis case.

   **Returns:**
    The collection of analysis steps. **Example:**

 The following example retrieves the Abaqus analysis step
 collection Steps in ListSteps.
