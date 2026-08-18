# Relations (Object)

*** Represents the collection of relations of the part or the product.***  

 A relation computes values.
 A relation can belong to one of the following types:
 
 Formula
 It combines parameters to compute the value of one output parameter
 only. For example, the mass of a cuboid can be the output parameter
 of a formula, while the value is computed using the following parameters:

 Program
 It combines conditions and actions on parameters to compute one or
 several output parameter values. For example, the following is a program:

 Check
 It only contains conditions on parameter values.
 For example, the following is a check:


 The parameters should be defined previously.
 
 The following example shows how to retrieve the collection of relations
 from a newly created part document: 

 
   **See also:** 
   , , , 

---

 ## Property Index
 
    [**Optimizations**](#Optimizations)
  Returns the optimization collection.

 ## Method Index
 
    [**CreateCheck**](#CreateCheck)
  Creates a check relation and adds it to the part's
 collection of relations.
 
    [**CreateDesignTable**](#CreateDesignTable)
  Creates a design table based on a file organized in an vertical way and adds it to the part's
 collection of relations.
 
    [**CreateFormula**](#CreateFormula)
  Creates a formula relation and adds it to the part's
 collection of relations.
 
    [**CreateHorizontalDesignTable**](#CreateHorizontalDesignTable)
  Creates a design table based on a file organized in an horizontal way and adds it to the part's
 collection of relations.
 
    [**CreateLaw**](#CreateLaw)
  Creates a law relation and adds it to the part's
 collection of relations.
 
    [**CreateProgram**](#CreateProgram)
  Creates a program relation and adds it to the part's
 collection of relations.
 
    [**CreateRuleBase**](#CreateRuleBase)
  Creates a rulebase.
 
    [**CreateSetOfEquations**](#CreateSetOfEquations)
  Creates a set of equations.
 
    [**CreateSetOfRelations**](#CreateSetOfRelations)
  Creates a set of relations and appends it to a parent object.
 
    [**GenerateXMLReportForChecks**](#GenerateXMLReportForChecks)
  Generates an XML Report on all checks in the current document.
 
    [**Item**](#Item)
  Retrieves a relation using its index or its name from the
 Relations collection.
 
    [**Remove**](#Remove)
  Removes a relation from the Relations collection.
 
    [**SubList**](#SubList)
  Returns a sub-collection of relations aggregated to an object.

 ## Properties   

 ## Methods   

   **Parameters:**

     iName
       The check name
 
     iComment
       A description of the check
 
     iCheckBody
       The check definition

   **Returns:** 
    The created check 
 **Example:**
 
 This example creates the maximummass check relation
 and adds it to the newly created part:


   **Parameters:**

     iName
       The design table name
 
     iComment
       A description of the design table
 
     iCopyMode

   **Returns:** 
    The created design table 
 **Example:**
 
 This example creates the dt design table
 and adds it to the newly created part:


   **Parameters:**

     iName
       The formula name
 
     iComment
       A description of the formula
 
     iOutputParameter
       The parameter which stores the result of the formula
 
     iFormulaBody
       The formula definition

   **Returns:** 
    The created formula 
 **Example:**
 
 This example creates the computemass formula relation
 and adds it to the newly created part:


   **Parameters:**

     iName
       The design table name
 
     iComment
       A description of the design table
 
     iCopyMode

   **Returns:** 
    The created design table 
 **Example:**
 
 This example creates the dt design table
 and adds it to the newly created part:


   **Parameters:**

     iName
       The law name
 
     iComment
       A description of the law
 
     iLawBody
       The law definition

   **Returns:** 
    The created law

   **Parameters:**

     iName
       The program name
 
     iComment
       A description of the program
 
     iProgramBody
       The program definition

   **Returns:** 
    The created program 
 **Example:**
 
 This example creates the selectdepth program relation
 and adds it to the newly created part:


   **Parameters:**

     iName
      The name of the rulebase.

   **Returns:** 
       The created rulebase.
 
   **See also:** 

   **Parameters:**

     iName
    The name of the set of equation. 
     iComment
    The comment of the set of equation. 
     iFormulaBody
    The body of the set of equation " a==b+4; c &le; 90". 

   **Returns:** 
      The created set of equations

   **Parameters:**

     iParent
    The object to which the set is appended

   **Parameters:**

     iName
    The name of the XML file

   **Parameters:**

     iIndex
      The index or the name of the relation to retrieve from
   the collection of relations.
   As a numerics, this index is the rank of the relation
   in the collection.
   The index of the first relation in the collection is 1, and
   the index of the last relation is Count.
   As a string, it is the name you assigned to the relation using
   the 

 property or when creating the relation. 
   **Returns:** 
    The retrieved relation 
 **Example:**
 
 This example retrieves the last relation in the relations
 collection. 


   **Parameters:**

     iIndex
      The index or the name of the relation to remove from
   the collection of relations.
   As a numerics, this index is the rank of the relation
   in the collection.
   The index of the first relation in the collection is 1, and
   the index of the last relation is Count.
   As a string, it is the name you assigned to the relation using
   the 

 property or when creating the relation. 
 **Example:**
 
 This example removes the relation named density from
 the relations collection.


   **Parameters:**

     iFeature
    The object used to filter the the whole relation collection 
 to get the resulting sub-collection.
 
     iRecursively
    A flag to specify if children parameters are to be searched for in the returned collection

   **Returns:** 
    The resulting sub-collection
 
 **Example:**
 
 This example shows how to get a collection of relations that are under a Pad


---
