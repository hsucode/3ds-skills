# Part (Object)

*** The root level object inside a PartDocument object.***  

 **Role**: It aggregates all the objects making up the part document.
   
It provides many factories and collections. The collections list only the direct children of the part.
  allows to get all objects of one type. 

   **See also:** 

---

 ## Property Index
 
    [**AnnotationSets**](#AnnotationSets)
  Returns the collection object containing the annotation sets.
 
    [**AxisSystems**](#AxisSystems)
  Returns the collection object containing the coordinate systems.
 
    [**Bodies**](#Bodies)
  Returns the collection object containing the bodies that are direct children of the part.
 
    [**Constraints**](#Constraints)
  Returns the collection object containing the part constraints.
 
    [**Density**](#Density)
  Returns the part density.
 
    [**GeometricElements**](#GeometricElements)
  Returns the collection object containing the part geometrical elements.
 
    [**HybridBodies**](#HybridBodies)
  Returns the collection object containing the hybrid bodies that are direct children of the part.
 
    [**HybridShapeFactory**](#HybridShapeFactory)
  Returns the part hybrid shape factory.
 
    [**InWorkObject**](#InWorkObject)
  Returns or sets the in work object of the part.
 
    [**MainBody**](#MainBody)
  Returns or sets the main body of the part.
 
    [**OrderedGeometricalSets**](#OrderedGeometricalSets)
  Returns the collection object containing the ordered geometrical sets of the part.
 
    [**OriginElements**](#OriginElements)
  Returns the object defining the part 3D reference axis system.
 
    [**Parameters**](#Parameters)
  Returns the collection object containing the part parameters.
 
    [**Relations**](#Relations)
  Returns the collection object containing the part relations.
 
    [**ShapeFactory**](#ShapeFactory)
  Returns the part shape factory.
 
    [**SheetMetalFactory**](#SheetMetalFactory)
  Returns the sheet metal factory of the part.
 
    [**SheetMetalParameters**](#SheetMetalParameters)
  Returns the sheet metal parameters of the part.
 
    [**UserSurfaces**](#UserSurfaces)
  Returns the collection object containing the user surfaces.

 ## Method Index
 
    [**Activate**](#Activate)
  Unsuppresses an object for the update process.
 
    [**CreateReferenceFromBRepName**](#CreateReferenceFromBRepName)
  Creates a reference from a GenericNaming label.
 
    [**CreateReferenceFromName**](#CreateReferenceFromName)
  Creates a reference from a GenericNaming label.
 
    [**CreateReferenceFromObject**](#CreateReferenceFromObject)
  Creates a reference from a operator.
 
    [**FindObjectByName**](#FindObjectByName)
  Finds an object that is not a collection by its name.
 
    [**GetCustomerFactory**](#GetCustomerFactory)
  Returns a customer factory from a code string defined by the customer.
 
    [**Inactivate**](#Inactivate)
  Suppresses an object from being updated.
 
    [**IsInactive**](#IsInactive)
  Indicates whether an object is deactivated.
 
    [**IsUpToDate**](#IsUpToDate)
  Indicates whether an object needs to be updated.
 
    [**Update**](#Update)
  Updates of the part result with respect to its specifications.
 
    [**UpdateObject**](#UpdateObject)
  Updates an object with respect to its specifications.

 ## Properties   

 **Example:**
 The following example returns in annotationSets the annotation sets
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in axisSystems the coordinate systems
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in bodiesColl the collection
 of the bodies of the partRoot part from the
 partDoc part document:


 **Example:**
 The following example returns in csts the constraints
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example displays the density
 of the part:


 **Example:**
 The following example returns in geomElts the 3D elements
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in hybridBodiesColl the collection
 of hybrid bodies of the partRoot part from the
 partDoc part document:


 **Example:**
 The following example returns in hybridShapeFact the hybrid shape factory
 of the partRoot part from the partDoc part document:


 **Example:**


 **Example:**
 The following example returns the main body 
 of the part of the current document.


 **Example:**
 The following example returns in ogsColl the collection
 of ordered geometrical sets of the partRoot part from the
 partDoc part document:


 **Example:**
 The following example returns in originElts the origin
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in params the parameters
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in rels the relations
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in shapeFact the shape factory
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in sheetMetalFact the sheet metal factory
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in sheetMetalParm the sheet metal parameters
 of the partRoot part from the partDoc part document:


 **Example:**
 The following example returns in userSurfaces the user surfaces
 of the partRoot part from the partDoc part document:


 ## Methods   

   **Parameters:**

     iObject
      The object to unsuppress for the update process

 **Example:**
 The following example unsuppresses the pad1 pad:


   **Parameters:**

     iLabel
      The GenericNaming identification for an object.
   This is a cryptic form for "the edge surrounded by the face extruded
   from line.12 of sketch.4 and the face...")
 
     iObjectContext
      The Object Context of Resolution 
   This is the feature used for label GenericNaming resolution     

   **Returns:** 
    The reference to a B-Rep sub-element such a face or an edge

   **Parameters:**

     iLabel
      The GenericNaming identification for an object.
   This is a cryptic form for "the edge surrounded by the face extruded
   from line.12 of sketch.4 and the face...")

   **Returns:** 
    The reference to a B-Rep sub-element such a face or an edge

   **Parameters:**

     iObject
      The geometric object to be referenced.
   It can be a plane, a line or a point.

   **Returns:** 
    The reference to the object. This way, a direction can be either an edge of a pad or a 3D line.

   **Parameters:**

     iObjName
      The name to be searched

   **Returns:** 
    The object, if found 
 **Example:**
 The following example tests if the object was found:


   **Parameters:**

     iFactoryIID
   	The code name of the factory

   **Parameters:**

     iObject
      The object to suppress from being updated

 **Example:**
 The following example suppresses the pad1 pad
 from being updated:


   **Parameters:**

     iObject
      The object to examine

 **Example:**
 The following example returns in isInactive
 whether the pad1 pad is deactivated:


   **Parameters:**

     iObject
      The object to examine

 **Example:**
 The following example returns in isuptodate whether
 the pad1 pad is up-to-date:


 **Example:**
 The following example update the part:


   **Parameters:**

     iObject
      The object to be updated

 **Example:**
 The following example updates Pad.1:


---
