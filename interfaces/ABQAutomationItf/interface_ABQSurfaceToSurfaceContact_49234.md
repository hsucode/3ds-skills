# ABQSurfaceToSurfaceContact (Object)

***   Represents an Abaqus contact pair (ABQSurfaceToSurfaceContact) object.***

 **Role:** Access an Abaqus contact pair object or determine its properties.

 ## Property Index

    [**AdjustMethod**](#AdjustMethod)
  Sets or returns the method type in a contact pair.

    [**AdjustToleranceVal**](#AdjustToleranceVal)
 Sets or returns the tolerance value of the contact pair.

    [**ConnectionProperty**](#ConnectionProperty)
  Sets or returns the connection property in a contact pair.

    [**FormulationOption**](#FormulationOption)
  Sets or returns the formulation option in a contact pair.

    [**InteractionProperty**](#InteractionProperty)
  Sets or returns the interaction property in a contact pair.

    [**InterferenceFit**](#InterferenceFit)
  Assigns / gets interference fit of a contact pair.

    [**InterferenceFitAmplitude**](#InterferenceFitAmplitude)
  Assigns / gets interference fit amplitude of a contact pair.

    [**Sliding**](#Sliding)
  Sets or returns the sliding type in a contact pair.

    [**SwapMasterSlave**](#SwapMasterSlave)
  Returns the activation status if the master surface is swapped  as slave surface.

    [**UseAutomaticGeometrySmoothing**](#UseAutomaticGeometrySmoothing)
  Returns a boolean indicating whether automatic geometry smoothing is used for the contact pair

    [**UseInterferenceFitAmplitude**](#UseInterferenceFitAmplitude)
  Returns a boolean indicating whether amplitude
  is used in the interference fit for a contact pair

    [**UseMasterNegativeSide**](#UseMasterNegativeSide)
  Returns the activation status if the master surface is specified as the negative side.

    [**UseSlaveNegativeSide**](#UseSlaveNegativeSide)
  Returns the activation status if the slave surface is specified as the negative side.

 ## Method Index

    [**AddSupportFromConstraint**](#AddSupportFromConstraint)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**AddSupportFromReference**](#AddSupportFromReference)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**RemoveInterferenceFit**](#RemoveInterferenceFit)
  Removes interference fit from a contact pair feature.

 ## Properties

 Sets or returns the method type in a contact pair.

   **Returns:**
    The method type. **
Legal values**:

 OVERCLOSED
 TOLERANCE

Sets or returns the tolerance value of the contact pair.

   **Returns:**
    The tolerance value of the contact pair.

 Sets or returns the connection property in a contact pair.

   **Returns:**
    The connection property.

 Sets or returns the formulation option in a contact pair.

   **Returns:**
    Formulation option type. **
Legal values**:

 SURFACETOSURFACE
 NODETOSURFACE


 Assigns / gets interference fit of a contact pair.
 This can be assigned to contact pairs created in structual case except initialization step.

   **Returns:**
       The interference magnitude for gradual interference with uniform overclosure.

 returns 0 if no interference fit is defined.
 Usage:
   Dim abqSurfCont As ABQSurfaceToSurfaceContact
   Dim clearance As double
   Set clearance = 2.5
   abqSurfCont.InterferenceFit = clearance

 Assigns / gets interference fit amplitude of a contact pair.

   **Returns:**
       The interference fit amplitude for gradual interference with uniform overclosure.

 returns NULL if no interference fit is defined.

 returns E_FAIL if unable to find amplitude object.
 Usage:
   Dim abqSurfCont As ABQSurfaceToSurfaceContact
   Dim clearance As double
   Set clearance = 2.5
   abqSurfCont.InterferenceFit = clearance
   Dim Amp As ABQProperty
   ....(Get the amplitude property)
   abqSurfCont.InterferenceFitAmplitude = Amp;

 Sets or returns the sliding type in a contact pair.

   **Returns:**
    The sliding type. **
Legal values**:

 FINITE
 SMALL


 Returns a boolean indicating whether automatic geometry smoothing is used for the contact pair

   **Returns:**
    boolean specifying whether automatic geometry smoothing is active. **
Legal values**:

 TRUE
 FALSE


 Returns the activation status if the slave surface is specified as the negative side.

   **Returns:**
    A boolean specifying whether the slave surface is specified as the negative side.

 ## Methods

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the contact is applied.

     iSupport
        The CATIA Constraint specifying the region to which the contact is applied.

 Refer: CATIAReference, CATIAProduct

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iReference
        The CATIA Reference specifying the object to which the contact is applied.

     iSupport
        The CATIA Reference specifying the region to which the contact is applied.

 Refer: CATIAReference

 Removes interference fit from a contact pair feature.
