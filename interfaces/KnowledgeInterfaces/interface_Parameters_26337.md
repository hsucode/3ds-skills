# Parameters (Object)

*** Represents the Parameters collection of the part or the product.***  

 The following example shows how to retrieve it:

""---

 ## Property Index
 
    [**RootParameterSet**](#RootParameterSet)
  Returns the root parameter set of a document.
 
    [**Units**](#Units)
  Returns the collection of units.

 ## Method Index
 
    [**CreateBoolean**](#CreateBoolean)
  Creates a boolean parameter and adds it to
 the part's collection of  parameters.
 
    [**CreateDimension**](#CreateDimension)
  Creates a user dimension and adds it to
 the part's collection of  parameters.
 
    [**CreateInteger**](#CreateInteger)
  Creates an integer parameter and adds it to
 the part's collection of  parameters.
 
    [**CreateList**](#CreateList)
  Creates a list parameter and adds it to
 the part's collection of  parameters.
 
    [**CreateReal**](#CreateReal)
  Creates a real parameter and adds it to
 the part's collection of  parameters.
 
    [**CreateSetOfParameters**](#CreateSetOfParameters)
  Creates a set of parameters and appends it to argument iFather.
 
    [**CreateString**](#CreateString)
  Creates a string parameter and adds it to
 the part's collection of  parameters.
 
    [**GetNameToUseInRelation**](#GetNameToUseInRelation)
  Returns a correct name of a feature to use it in a relation.
 
    [**Item**](#Item)
  Retrieves a parameter  using its index or its name from the
 from the Parameters collection.
 
    [**Remove**](#Remove)
  Removes a parameter from the Parameters collection.
 
    [**SubList**](#SubList)
  Returns a sub-collection of parameters aggregated to an object.

 ## Properties   

 ## Methods   

   **Parameters:**

     iName
       The parameter name
 
     iValue
       The parameter value

 **Example:**
 
 This example creates the checked boolean parameter
 and adds it to the newly created part:


   **Parameters:**

     iName
       The dimension name
 
     iMagnitude
       The dimension magnitude.
    Units are those of the IS system.
    Valid magnitudes are:
    
    "LENGTH": the unit is the meter.
    "ANGLE": the unit is the radian.
    
    The 

 object provides the 
 method    with which you may express the value in any unit for a given
    dimension (see the example below).
 
     iValue
       The dimension value provided as a real number
 
 **Example:**
 
 This example creates a LENGTH dimension
 and adds it to the newly created part. The initial value
 is expressed in meters. The new value is expressed in 
 millimeters. 


   **Parameters:**

     iName
       The parameter name
 
     iValue
       The parameter value

 **Example:**
 
 This example creates the RevisionNumber integer parameter
 and adds it to the newly created part:


   **Parameters:**

     iName
       The parameter name

 **Example:**
 
 This example creates the ListName list parameter
 and adds it to the newly created part:


   **Parameters:**

     iName
       The parameter name
 
     iValue
       The parameter value

 **Example:**
 
 This example creates the ReliabilityRate real parameter
 and adds it to the newly created part:


   **Parameters:**

     iName
       The parameter name
 
     iValue
       The parameter value

 **Example:**
 
 This example creates the responsible string parameter
 and adds it to the newly created part:


   **Parameters:**

     iIndex
      The index or the name of the parameter to retrieve from
   the collection of parameters.
   As a numerics, this index is the rank of the parameter
   in the collection.
   The index of the first parameter in the collection is 1, and
   the index of the last parameter is Count.
   As a string, it is the name you assigned to the parameter using
   the 

 property or when creating the parameter. 
 **Example:**
 
 This example retrieves the last parameter in the parameters
 collection:


   **Parameters:**

     iIndex
      The index or the name of the parameter to remove from
   the collection of parameters.
   As a numerics, this index is the rank of the parameter
   in the collection.
   The index of the first parameter in the collection is 1, and
   the index of the last parameter is Count.
   As a string, it is the name you assigned to the parameter using
   the 

 property or when creating the parameter. 
 **Example:**
 
 This example removes the "depth" parameter from the parameters
 collection. 


   **Parameters:**

     iObject
    The object used to filter the whole parameter 
 collection to get the resulting sub-collection.
 
     iRecursively
    A flag to specify if children parameters are to be searched for in the returned collection
 
 **Example:**
 
 This example shows how to retrieve a collection of parameters that are
 associated to a Pad.


---
