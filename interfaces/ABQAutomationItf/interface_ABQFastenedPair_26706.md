# ABQFastenedPair (Object)

*** Represents an Abaqus Fastened Pair (ABQFastenedPair) object.***

 ## Property Index

    [**AdjustSlaveNode**](#AdjustSlaveNode)
   Sets or returns the adjust slave node flag.

    [**ConnectionProperty**](#ConnectionProperty)
  This property has been deprecated.

    [**FormulationOption**](#FormulationOption)
  Sets or returns the formulation option.

    [**IncludeShellThickness**](#IncludeShellThickness)
   Sets or returns the include shell element thickness flag.

    [**InvertMasterSurface**](#InvertMasterSurface)
   Sets or returns the invert master surface flag.

    [**InvertSlaveSurface**](#InvertSlaveSurface)
   Sets or returns the invert slave surface flag.

    [**PositionTolerance**](#PositionTolerance)
  Sets or returns the position tolerance.

    [**PositionToleranceVal**](#PositionToleranceVal)
  Sets or returns the position tolerance value.

    [**SwapMasterSlave**](#SwapMasterSlave)
  Sets or returns the swap master/slave surface flag.

 ## Method Index

    [**AddSupportFromAnalysisEntity**](#AddSupportFromAnalysisEntity)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**AddSupportFromConstraint**](#AddSupportFromConstraint)
  Creates a new support and adds it to the description of the Analysis Entity.

 ## Properties

  Sets or returns the adjust slave node flag.

 This property has been deprecated.  Use the AddSupportFromAnalysisEntity
 instead.

 Sets or returns the formulation option.

   **Returns:**
    The formulation option. **
Legal values**:

 SOLVERDEFAULT
 SURFACETOSURFACE
 NODETOSURFACE

  Sets or returns the include shell element thickness flag.

  Sets or returns the invert master surface flag.

  Sets or returns the invert slave surface flag.

 Sets or returns the position tolerance.

   **Returns:**
    The position tolerance **
Legal values**:

 COMPUTED
 SPECIFIED

 Sets or returns the position tolerance value.

 Sets or returns the swap master/slave surface flag.

 ## Methods

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the contact is applied.

     iEntity
        The CATIA Analysis Entity specifying the region to which the contact is applied.

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the contact is applied.

     iConstraint
        The CATIA Constraint specifying the region to which the contact is applied.
