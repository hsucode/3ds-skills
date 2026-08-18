# HybridShapeExtractMulti (Object)

*** Represents the hybrid shape ExtractMulti feature object.***  

 **Role**: To access the data of the hybrid shape ExtractMulti feature object.
 Use the  CATIAHybridShapeFactory to create a HybridShapeExtractMulti object.
 
   **See also:** 

---

 ## Method Index
 
    [**AddConstraint**](#AddConstraint)

    [**AddConstraintTolerant**](#AddConstraintTolerant)
  Adds a constraint to the list of Extracted Elements.
 
    [**GetAngularThreshold**](#GetAngularThreshold)
  Returns the AngularThreshold of the list of constraints at specified position.
 
    [**GetAngularThresholdActivity**](#GetAngularThresholdActivity)
  Returns the AngularThresholdActivity of the list of constraints at specified position.
 
    [**GetComplementaryExtractMulti**](#GetComplementaryExtractMulti)
  Returns the Complementary flag checked/unchecked of the list of constraints at specified position.
 
    [**GetCurvatureThreshold**](#GetCurvatureThreshold)
  Returns the CurvatureThreshold of the list of constraints at specified position.
 
    [**GetCurvatureThresholdActivity**](#GetCurvatureThresholdActivity)
  Returns the CurvatureThresholdActivity of the list of constraints at specified position.
 
    [**GetDistanceThreshold**](#GetDistanceThreshold)
  Returns the DistanceThreshold of the list of constraints at specified position.
 
    [**GetDistanceThresholdActivity**](#GetDistanceThresholdActivity)
  Returns the DistanceThresholdActivity of the list of constraints at specified position.
 
    [**GetElement**](#GetElement)
  Returns the sub element used as init for the propagation.
 
    [**GetIsFederated**](#GetIsFederated)
  Returns the IsFederated flag checked/unchecked of the list of constraints at specified position.
 
    [**GetListOfConstraints**](#GetListOfConstraints)
  Returns the list of Extracted Elements.
 
    [**GetNbConstraints**](#GetNbConstraints)
  Returns number of constraints in the list of Extracted Elements.
 
    [**GetPropagationType**](#GetPropagationType)
  Returns the type of propagation of the list of constraints at specified position.
 
    [**GetSupport**](#GetSupport)
  Returns the support of the list of constraints at specified position.
 
    [**RemoveElement**](#RemoveElement)
  Removes the body to be extracted from the list of constraints at specified position.
 
    [**ReplaceElement**](#ReplaceElement)
  Replaces an element to extract in the list of constraints at specified position.
 
    [**SetAngularThreshold**](#SetAngularThreshold)
  Sets the AngularThreshold in the list of constraints at specified position.
 
    [**SetAngularThresholdActivity**](#SetAngularThresholdActivity)
  Sets the AngularThresholdActivity in the list of constraints at specified position.
 
    [**SetComplementaryExtractMulti**](#SetComplementaryExtractMulti)
  Sets the Complementary flag checked/unchecked in the list of constraints at specified position.
 
    [**SetCurvatureThreshold**](#SetCurvatureThreshold)
  Sets the CurvatureThreshold in the list of constraints at specified position.
 
    [**SetCurvatureThresholdActivity**](#SetCurvatureThresholdActivity)
  Sets the CurvatureThresholdActivity in the list of constraints at specified position.
 
    [**SetDistanceThreshold**](#SetDistanceThreshold)
  Sets the DistanceThreshold in the list of constraints at specified position.
 
    [**SetDistanceThresholdActivity**](#SetDistanceThresholdActivity)
  Sets the DistanceThresholdActivity in the list of constraints at specified position.
 
    [**SetElement**](#SetElement)
  Sets the sub element used as init for the propagation.
 
    [**SetIsFederated**](#SetIsFederated)
  Sets the IsFederated flag checked/unchecked in the list of constraints at specified position.
 
    [**SetPropagationType**](#SetPropagationType)
  Sets the type of propagation for the ExtractMulti in the list of constraints at specified position.
 
    [**SetSupport**](#SetSupport)
  Sets the support of the list of constraints at specified position.

 ## Methods   

   **Deprecated:** 
     V5R16 CATIAHybridShapeExtractMulti#AddConstraintTolerant
 Adds a constraint to the list of Extracted Elements.
   
   **Parameters:**

     iConstraint
            The constraint to add.
   
     iType
            the type of propagation for the ExtractMulti.
   
     iComplementaire
            the Complementary flag checked/unchecked for for the constraint.
   
     iIsFederated
            the Federated flag checked/unchecked for the constraint.
   
     iCrvtreThsld
            the CurvatureThreshold for the constraint.
   
     iPos
            The position at which the element is to be added in the list of constraints.
 
 **Example**:
 
 This example adds a body in the list of constraints at specified position
 with the type of propagation, the Federated flag and the CurvatureThreshold 
 of the `HybShpExtractMulti` hybrid shape ExtractMulti.


   **Parameters:**

     iConstraint
            The constraint to add.
   
     iType
            the type of propagation for the ExtractMulti.
   
     iComplementaire
            the Complementary flag checked/unchecked for for the constraint.
   
     iIsFederated
            the Federated flag checked/unchecked for the constraint.
   
     iDistreThsld
            the DistanceThreshold for the constraint.
   
     iAngtreThsld
            the AngularThreshold for the constraint.
   
     iCrvtreThsld
            the CurvatureThreshold for the constraint.
   
     iPos
            The position at which the element is to be added in the list of constraints.
 
 **Example**:
 
 This example adds a body in the list of constraints at specified position
 with the type of propagation, the Federated flag and the CurvatureThreshold 
 of the `HybShpExtractMulti` hybrid shape ExtractMulti.


 **Example**:
 
 This example retrieves the AngularThreshold in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `AngularThH`.


 **Example**:
 
 This example retrieves the AngularThresholdActivity of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `AngularActivity `.


 **Example**:
 
 This example retrieves the Complementary flag in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `Complementaire`.


 **Example**:
 
 This example retrieves the CurvatureThreshold in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `CurvatureThH`.


 **Example**:
 
 This example retrieves the CurvatureThresholdActivity of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `CurvatureActivity `.


 **Example**:
 
 This example retrieves the DistanceThreshold in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `DistanceThH`.


 **Example**:
 
 This example retrieves the DistanceThresholdActivity of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `DistanceActivity `.


 **Example**:
 
 This example retrieves the sub element in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `Elem`.


   **See also:** 

 **Example**:
 
 This example retrieves the federated flag in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `IsFederated`.


   **Parameters:**

     oListOfExtractedConstraints
            The list of constraints. It is returned as an array of nbconstraints in SafeArrayVariant. 
 
 **Example**:
 
 This example returns the list of constraints
 of the `HybShpExtractMulti` hybrid shape ExtractMulti.

 
  Note: You can access each constraint as follows:
 
    `1` is in `oListOfExtractedConstraints(0)`
    `2` is in `oListOfExtractedConstraints(1)`
    `nbconstraints` is in `oListOfExtractedConstraints(nbconstraints-1)`

   **Parameters:**

     oNbConstraints
            number of constraints in the list of Extracted Elements.
 
 **Example**:
 
 This example returns number of constraints in the list of constraints
 of the `HybShpExtractMulti` hybrid shape ExtractMulti.


 **Example**:
 
 This example retrieves the PropagationType in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `TypePropag`.


   **Parameters:**

     oSupport
            The support.

   **Parameters:**

     iPosition
          Position at which the body is to be removed
 
 **Example**:
 
 This example removes the body from the list of constraints at specified position
 of the `HybShpExtractMulti` hybrid shape ExtractMulti.


   **Parameters:**

     iExtractToReplace
            The element to replace.
   
     iNewExtract
            The new element.
   
     iPos
            The position at which the element is to be replaced in the list of constraints.
 
 **Example**:
 
 This example replaces the body from the list of constraints at specified position
 of the `HybShpExtractMulti` hybrid shape ExtractMulti.


 **Example**:
 
 This example sets the AngularThreshold of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `AngularThH`.


 **Example**:
 
 This example sets the AngularThresholdActivity in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `AngularActivity `.


 **Example**:
 
 This example sets the Complementary flag of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `Complementaire`.


 **Example**:
 
 This example sets the CurvatureThreshold of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `CurvatureThH`.


 **Example**:
 
 This example sets the CurvatureThresholdActivity in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `CurvatureActivity `.


 **Example**:
 
 This example sets the DistanceThreshold of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `DistanceThH`.


 **Example**:
 
 This example sets the DistanceThresholdActivity in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `DistanceActivity `.


 **Example**:
 
 This example sets the sub element in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `Elem`.


   **See also:** 

 **Example**:
 
 This example sets the federated flag in the list of constraints at specified position of 
 the `hybShpExtractMulti` in `IsFederated`.


 **Example**:
 
 This example sets the PropagationType of the list of constraints at specified position of 
 the `hybShpExtractMulti` in `TypePropag`.


   **Parameters:**

     oSupport
            The support.

---
