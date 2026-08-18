# HybridShapeAssemble (Object)

*** Represents the hybrid shape assemble feature object.***  

 **Role**: To access the data of the hybrid shape assemble feature object.
 This data includes:
  
	-  A list of the assembled elements
	-  Some methods to access this data 
  
 Use the  CATIAHybridShapeFactory to create a HybridShapeAssemble object.
 
   **See also:** 

---

 ## Property Index
 
    [**Invert**](#Invert)
   Returns or sets the invert mode.

 ## Method Index
 
    [**AddElement**](#AddElement)
  Adds an element to the hybrid shape assemble feature object.
 
    [**AddSubElement**](#AddSubElement)
  Adds a sub element to the hybrid shape assemble feature object.
 
    [**AppendFederatedElement**](#AppendFederatedElement)
  Appends an init to the list of elements to federate.
 
    [**GetAngularTolerance**](#GetAngularTolerance)
  Get the anglular tolerance.
 
    [**GetAngularToleranceMode**](#GetAngularToleranceMode)
  Get the anglular tolerance mode.
 
    [**GetConnex**](#GetConnex)
  Get the connex checker flag.
 
    [**GetDeviation**](#GetDeviation)
  Get the deviation value.
 
    [**GetElement**](#GetElement)
  Retrieves an element used by the hybrid shape assemble feature object.
 
    [**GetElementsSize**](#GetElementsSize)
  Returns the size of the list of elements to assemble in the hybrid shape assemble feature object.
 
    [**GetFederatedElement**](#GetFederatedElement)
  Retrieves an federated inits used by the hybrid shape assemble feature object.
 
    [**GetFederatedElementsSize**](#GetFederatedElementsSize)
  Gets the number of federated inits.
 
    [**GetFederationPropagation**](#GetFederationPropagation)
  Gets the propagation mode of the federation.
 
    [**GetManifold**](#GetManifold)
  Get the manifold checker flag.
 
    [**GetSimplify**](#GetSimplify)
  Get the simplify flag.
 
    [**GetSubElement**](#GetSubElement)
  Retrieves a sub element used by the hybrid shape assemble feature object.
 
    [**GetSubElementsSize**](#GetSubElementsSize)
  Returns the size of the list of sub-elements to remove in the hybrid shape assemble feature object.
 
    [**GetSuppressMode**](#GetSuppressMode)
  Get the SuppressMode flag.
 
    [**GetTangencyContinuity**](#GetTangencyContinuity)
  Get the tangency continuity checker flag.
 
    [**RemoveElement**](#RemoveElement)
  Removes an element used by the hybrid shape assemble feature object.
 
    [**RemoveFederatedElement**](#RemoveFederatedElement)
  Removes an element to the list of elements to federate.
 
    [**RemoveSubElement**](#RemoveSubElement)
  Removes a sub element used by the hybrid shape assemble feature object.
 
    [**ReplaceElement**](#ReplaceElement)
  Replaces the element at specified position in the hybrid shape assemble feature object.
 
    [**SetAngularTolerance**](#SetAngularTolerance)
  Set the anglular tolerance.
 
    [**SetAngularToleranceMode**](#SetAngularToleranceMode)
  Set the anglular tolerance mode.
 
    [**SetConnex**](#SetConnex)
  Set the connex checker flag.
 
    [**SetDeviation**](#SetDeviation)
  Set the deviation value.
 
    [**SetFederationPropagation**](#SetFederationPropagation)
  Sets the propagation mode of federation.
 
    [**SetManifold**](#SetManifold)
  Set the manifold checker flag.
 
    [**SetSimplify**](#SetSimplify)
  Set the simplify flag.
 
    [**SetSuppressMode**](#SetSuppressMode)
  Set the SuppressMode flag.
 
    [**SetTangencyContinuity**](#SetTangencyContinuity)
  Set the tangency continuity checker flag.

 ## Properties   

 ## Methods   

   **Parameters:**

     iElement
   		The element to add to the hybrid shape assemble feature object.
   
Sub-element(s) supported (see 

 object):  
, 
 and 
. 
 **Examples**:
 
 The following example adds the `iElement` feature object to the 
 `HybridShapeAssemble` object.


   **Parameters:**

     iSubElement
   		The sub element to remove to the hybrid shape assemble feature object.

   **Parameters:**

     iElement
         Element to append.

   **See also:** 

   **Parameters:**

     oValue
   		The anglular tolerance.

   **Parameters:**

     oValue
   		The anglular tolerance mode.

   **Parameters:**

     oConnex

   **Parameters:**

     odeviation
   		The deviation.

   **Parameters:**

     iRank
   		The rank of the element to read.
 
 **Examples**:
 
 The following example gets the `oElement` feature object of the 
 `HybridShapeAssemble` object at the position `iRank`.


   **Parameters:**

     oSize
        Number of elements in the Assemble.
 
 **Example**:
 
 This example retrieves the number of elements
 in the `HybShpAssemble` hybrid shape assemble.


   **Parameters:**

     iRank
   		The rank of the element to read.
 
     oElement
        The federated element.

   **See also:** 

   **Parameters:**

     Size
         Number of elements.

   **Parameters:**

     i
         type of propagation (0: No, 1: All, 2: Continuity, 3:Tangency).

   **Parameters:**

     oManifold

   **Parameters:**

     oSimplify

   **Parameters:**

     iRank
   		The rank of the subelement to read.

   **Parameters:**

     oSize
        Number of sub elements in the Assemble.
 
 **Example**:
 
 This example retrieves the number of sub elements
 in the `HybShpAssemble` hybrid shape assemble.


   **Parameters:**

     oSuppressMode

   **Parameters:**

     oTangencyContinuity

   **Parameters:**

     iRank
   		The rank of the element to remove.
 
 **Examples**:
 
 The following example removes the feature object from the 
 `HybridShapeAssemble` object at the position `iRank`.


   **Parameters:**

     iRank
         Position of the element to remove.

   **Parameters:**

     iRank
   		The rank of the element to remove.

   **Parameters:**

     iPos
        Position at which the element should be replaced.
 
     iElement
         Reference of the element to be inserted.
 
 **Example**:
 
 This example replaces the element in the `HybShpAssemble` assemble feature 
 at specified position `iPos`


   **Parameters:**

     iValue
   		The anglular tolerance.

   **Parameters:**

     iValue
   		The anglular tolerance mode.

   **Parameters:**

     iConnex

   **Parameters:**

     ideviation
   		The deviation.

   **Parameters:**

     i
         type of propagation (0: No, 1: All, 2: Continuity, 3:Tangency).

   **Parameters:**

     iManifold

   **Parameters:**

     iSimplify

   **Parameters:**

     iSuppressMode

   **Parameters:**

     iTangencyContinuity

---
