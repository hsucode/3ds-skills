# HybridShapeLawDistProj (Object)

*** Interface to law feature.***  

 **Role**: Allows you to access data of a law feature created by using  
 a reference line and a definition curve.
 
   **See also:** 

---

 ## Property Index
 
    [**AppliedUnitSymbol**](#AppliedUnitSymbol)
  Returns or sets the applied unit symbol for heterogeneous law.
 
    [**Definition**](#Definition)
  Returns or sets the definition curve of the law.
 
    [**MeasureUnitSymbol**](#MeasureUnitSymbol)
  Returns or sets the measure unit symbol for heterogeneous law.
 
    [**ParameterOnDefinition**](#ParameterOnDefinition)
  Queries whether evolution parameter is on reference curve (default) or on definition curve,or
 sets evolution parameter on reference curve  or on definition curve.
 
    [**PositiveDirectionOrientation**](#PositiveDirectionOrientation)
  Returns or sets the positive value direction.
 
    [**Reference**](#Reference)
  Returns or sets the reference line of the law.
 
    [**Scaling**](#Scaling)
  Returns or sets the scaling ratio of the law.

 ## Method Index
 
    [**GetAppliedUnitSymbol**](#GetAppliedUnitSymbol)
  Returns the applied unit symbol.
 
    [**GetMeasureUnitSymbol**](#GetMeasureUnitSymbol)
  Returns the measure unit symbol.
 
    [**GetPlaneNormal**](#GetPlaneNormal)
  Retrieves the support plane normal.
 
    [**IsHeterogeneousLaw**](#IsHeterogeneousLaw)
   Queries whether Heterogeneous Law mode is active or not.
 
    [**PutPlaneNormal**](#PutPlaneNormal)
  Sets the support plane normal.

 ## Properties   

 **Example**:
 
 This example retrieves in `ParOnDef` the ParameterOnDefinition status
 of the `hybridShapeLawDist` hybrid shape law feature.


 ## Methods   

   **Parameters:**

     oSymbol
       The symbol of applied unit
 
 **Example**:
 
 This example retrieves in `oSymbol` the applied unit symbol
 of the `hybridShapeLawDist` hybrid shape law feature.


   **Parameters:**

     oSymbol
       The symbol of measure unit
 
 **Example**:
 
 This example retrieves in `oSymbol` the measure unit symbol
 of the `hybridShapeLawDist` hybrid shape law feature.


   **Parameters:**

     oNormal
      The support plane normal

   **Parameters:**

     oHeterogeneousLaw
          heterogeneous law mode =  TRUE  :  Heterogeneous Law mode is active.
                              =  FALSE : Heterogeneous Law mode is inactive.

   **Parameters:**

     iNormal
      The support plane normal

---
