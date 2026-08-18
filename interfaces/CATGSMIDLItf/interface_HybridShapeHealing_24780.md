# HybridShapeHealing (Object)

*** Represents the hybrid shape healing feature object.***  

 **Role**: Allows to access to the body to process for a Healing feature.
 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
 
   **See also:** 

---

 ## Property Index
 
    [**CanonicFreeMode**](#CanonicFreeMode)
  Returns or sets the Canonic Free Mode of the healing.
 
    [**Continuity**](#Continuity)
  Returns or sets the continuity type of the healing.
 
    [**DistanceObjective**](#DistanceObjective)
  Returns the Distance Objective of the healing.
 
    [**MergingDistance**](#MergingDistance)
  Returns the Merging Distance of the healing.
 
    [**NoOfBodiesToHeal**](#NoOfBodiesToHeal)
  Returns the number of bodies to heal of the healing.
 
    [**NoOfEdgesToKeepSharp**](#NoOfEdgesToKeepSharp)
  Returns the number of edges to keep sharp of the healing.
 
    [**NoOfElementsToFreeze**](#NoOfElementsToFreeze)
  Returns the number of elements to heal of the healing.
 
    [**SharpnessAngle**](#SharpnessAngle)
  Returns the Sharpness Angle of the healing.
 
    [**TangencyAngle**](#TangencyAngle)
  Returns the Tangency Angle of the healing.
 
    [**TangencyObjective**](#TangencyObjective)
  Returns the Tangency Objective of the healing.

 ## Method Index
 
    [**AddBodyToHeal**](#AddBodyToHeal)
  Adds the body to be healed to the list.
 
    [**AddEdgeToKeepSharp**](#AddEdgeToKeepSharp)
  Adds the edge to be kept sharp while healing, to the list.
 
    [**AddElementsToFreeze**](#AddElementsToFreeze)
  Adds the body to be freezed while healing, to the list.
 
    [**GetBodyToHeal**](#GetBodyToHeal)
  Returns the body to be healed from the list at specified position.
 
    [**GetEdgeToKeepSharp**](#GetEdgeToKeepSharp)
  Returns the edge to be kept sharp from the list at specified position.
 
    [**GetElementToFreeze**](#GetElementToFreeze)
  Returns the element to be freezed from the list at specified position.
 
    [**RemoveBodyToHeal**](#RemoveBodyToHeal)
  Removes the body to be healed from the list at specified position.
 
    [**RemoveEdgeToKeepSharp**](#RemoveEdgeToKeepSharp)
  Removes the edge from the list of edges to be kept sharp at specified position.
 
    [**RemoveElementToFreeze**](#RemoveElementToFreeze)
  Removes the element from the list of elements to be freezed at specified position.
 
    [**ReplaceToHealElement**](#ReplaceToHealElement)
  Replaces an element to heal.
 
    [**SetDistanceObjective**](#SetDistanceObjective)
  Sets the distance objective for healing entity.
 
    [**SetMergingDistance**](#SetMergingDistance)
  Sets the Merging distance for healing entity.
 
    [**SetSharpnessAngle**](#SetSharpnessAngle)
  Sets the Sharpness Angle  for healing entity.
 
    [**SetTangencyAngle**](#SetTangencyAngle)
  Sets the distance objective for healing entity.
 
    [**SetTangencyObjective**](#SetTangencyObjective)
  Sets the tangency objective for healing entity.

 ## Properties   

   **Parameters:**

     oMode
    (For get_CanonicFreeMode)     Long parameter for retrieving the CanonicFreeMode.
   
     iMode
    (For set_CanonicFreeMode)     Long parameter for settingthe CanonicFreeMode.
 
 **Example**:
 
 This example sets and retrieves the CanonicFreeMode of the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     Continuity
         Parameter for the continuity. Legal values are 0 and 1
 
 **Example**:
 
 This example sets and retrieves the Continuity of the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     DistanceObjective
         Length parameter for retrieving the Distance Objective.
 
 **Example**:
 
 This example retrieves the DistanceObjective of the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     MergingDistance
         Length parameter for retrieving the Merging Distance.
 
 **Example**:
 
 This example retrieves the MergingDistance of the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     NumberOfbodies
        Number of bodies to heal in the healing.
 
 **Example**:
 
 This example retrieves the number of bodies to heal 
 of the `HybShpHealing` hybrid shape Healing.


   **Parameters:**

     NumberOfEdges
        Number of edges to keep sharp.
 
 **Example**:
 
 This example retrieves the number of edges to keep sharp 
 of the `HybShpHealing` hybrid shape Healing.


   **Parameters:**

     NumberOfElements
        Number of elements to freeze in the healing.
 
 **Example**:
 
 This example retrieves the number of elements to freeze 
 of the `HybShpHealing` hybrid shape Healing.


   **Parameters:**

     SharpnessAngle
         Angle parameter for retrieving the Sharpness Angle.
 
 **Example**:
 
 This example retrieves the Sharpness Angle of the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     TangencyAngle
         Angle parameter for retrieving the TangencyAngle.
 
 **Example**:
 
 This example retrieves the TangencyAngle of the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     TangencyObjective
         Length parameter for retrieving the Tangency Objective.
 
 **Example**:
 
 This example retrieves the TangencyObjective of the healing
 of the `HybShpHealing` hybrid shape healing.


 ## Methods   

   **Parameters:**

     Body
          Reference to the body to be added to the list.
 
 **Example**:
 
 This example adds the body to the list.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     Edge
          Reference to the Edge to be kept sharp
 
 **Example**:
 
 This example adds the Edge to the list of Edges to be kept sharp.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     Element
          Reference to the element to be freezed.
 
 **Example**:
 
 This example adds the body to the list of bodies to be freezed.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     Position
          Position at which the body is to be obtained
   
     Body
          Reference to the body obtained at specified position.
 
 **Example**:
 
 This example gets the body from the list by specifying the position.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     Position
          Position at which the element is to be obtained
   
     Edge
          Reference to the element obtained at specified position.
 
 **Example**:
 
 This example gets the Edge from the list of Edges to be kept sharp 
 by specifying the position of the `HybShpHealing` 
 hybrid shape healing.


   **Parameters:**

     Position
          Position at which the element is to be obtained
   
     Element
          Reference to the element obtained at specified position.
 
 **Example**:
 
 This example gets the element from the list of bodies to be freezed 
 by specifying the position of the `HybShpHealing` 
 hybrid shape healing.


   **Parameters:**

     iPosition
          Position at which the body is to be removed
 
 **Example**:
 
 This example removes the body from the list at specifying the position.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     iPosition
          Position at which the edge is to be removed
 
 **Example**:
 
 This example removes the edge from the list at specified position.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     Position
          Position at which the element is to be removed
 
 **Example**:
 
 This example removes the element from the list at specifying the position.
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     iIndex
            The position of the element to replace.
   
     iNewHeal
            The new element.

   **Parameters:**

     DistanceObjective
          Parameter containg the value of the distance objective to be set.
 
 **Example**:
 
 This example sets the distance objective for the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     MergingDistance
          Parameter containg the value of the merging distance to be set.
 
 **Example**:
 
 This example sets the merging distance for the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     SharpnessAngle
          Parameter containg the value of the Sharpness Angle to be set.
 
 **Example**:
 
 This example sets the Sharpness Angle for the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     TangencyAngle
          Parameter containg the value of the Tangency Angle to be set.
 
 **Example**:
 
 This example sets the Tangency Angle for the healing
 of the `HybShpHealing` hybrid shape healing.


   **Parameters:**

     TangencyObjective
          Parameter containg the value of the Tangency Objective to be set.
 
 **Example**:
 
 This example sets the Tangency Objective for the healing
 of the `HybShpHealing` hybrid shape healing.


---
