# ABQAnalysisCases (Object)

***  The collection of ABQAQUS analysis case objects attached to an ***

 object.

 ## Method Index

    [**Add**](#Add)
  Creates a new Abaqus analysis case and adds it to the collection of Abaqus analysis cases.

    [**Item**](#Item)
  Returns an Abaqus analysis case using its index or its name from the

    [**Remove**](#Remove)

 Removes an Abaqus analysis case using its index or its name from the collection of Abaqus analysis cases.

 ## Methods

 Creates a new Abaqus analysis case and adds it to the collection of Abaqus analysis cases.

   **Parameters:**

     iAnalysisType
      The type of Analysis Case to create.
   **
Legal values**:

      "STRUCTURAL"
      "THERMAL"
      "EXPLICIT_DYNAMICS"

   **Returns:**
    The Abaqus analysis case object that was created.
 The following example creates an Abaqus analysis case abqCase1:

 Returns an Abaqus analysis case using its index or its name from the
 collection.

   **Parameters:**

     iIndex
      The index or the name of the Abaqus analysis case to retrieve from
   the collection of Abaqus analysis cases.
   If the index is a number, it specifies the rank of the Abaqus analysis case
   in the collection. The index of the first Abaqus analysis case in the collection is 1,
   and the index of the last case is Count.
   If the index is a string, it specifies the name you assigned to the case using
   the CATIACollection::Name property.

   **Returns:**
    The specified ABQIAABQAnalysisCase.
 This example retrieves the fifth Abaqus analysis case in the collection and saves it in a variable called ThisCase. The example also retrieves the Abaqus analysis case
 named "MyCase" in the collection and saves it in a variable called ThatCase.

 Removes an Abaqus analysis case using its index or its name from the collection of Abaqus analysis cases.
This function works only in CAAV5 R13 onwards.

   **Parameters:**

     iIndex
      The index or the name of the Abaqus analysis case to retrieve from
   the collection of Abaqus analysis cases.
   If the index is a number, it specifies the rank of the Abaqus  analysis case
   in the collection. The index of the first Abaqus analysis case in the collection is 1,
   and the index of the last  analysis case is Count.
   If the index is a string, it specifies the name you assigned to the  analysis case using
   the CATIABase::Name property.
