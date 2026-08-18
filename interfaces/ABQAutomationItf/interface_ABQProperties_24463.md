# ABQProperties (Object)

***   The  collection of Abaqus property objects (ABQProperty) attached to an ***

 object.

 ## Method Index

    [**Add**](#Add)
  Creates a new Abaqus Property and adds it to the collection
 of Abaqus Properties.

    [**Item**](#Item)
  Returns an Abaqus property using its index or its name from the

    [**Remove**](#Remove)
  Removes a Abaqus property using its index or its name from the property collection.

 ## Methods

 Creates a new Abaqus Property and adds it to the collection
 of Abaqus Properties.

   **Parameters:**

     iPropertyType
       The type of the Property to create.
 **
Legal values**:

  "ABQTabularAmplitude"
  "ABQSmoothStepAmplitude"
  "ABQMechConnBehavior"
  "ABQThermalConnBehavior"
  "ABQPreTensionProperty"
  "ABQGasketProperty"

   **Returns:**
    oProperty    The Abaqus Property object that was created.
 The following example creates a Tabular Amplitude Property in the ABQProperties collection:

 Returns an Abaqus property using its index or its name from the
 collection.

   **Parameters:**

     iIndex
      The index or the name of the Abaqus property to retrieve from
   the collection of Abaqus properties.
   If the index is a number, it specifies the rank of the Abaqus property
   in the collection. The index of the first Abaqus property in the collection is 1,
   and the index of the last property is Count.
   If the index is a string, it specifies the name you assigned to the property using
   the CATIACollection::Name property.

   **Returns:**
    The specified
.

 Removes a Abaqus property using its index or its name from the property collection.

   **Parameters:**

     iIndex
      The index or the name of the Abaqus property to retrieve from
   the collection of Abaqus Properties.
   If the index is a number, it specifies the rank of the Abaqus property
   in the collection. The index of the first Abaqus property in the collection is 1,
   and the index of the last property is Count.
   If the index is a string, it specifies the name you assigned to the property using
   the CATIABase::Name property.
