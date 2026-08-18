# Product (Object)

*** Represents the product.***  

 The product is the object that helps you model your real products
 by building a tree structure whose nodes are product objects. Each
 of them may contain other product objects gathered in a product
 collection. The terminal product objects in the tree structure have
 no aggregated product collection.
 Even if all products are located somewhere in the product tree
 structure, some of them can be used as reference products to create
 other products named components, which are instances of the
 reference product. For example, the left front wheel
 in a car can be used as reference to create the other wheels.
 Be careful: some properties and methods are dedicated to reference
 objects only, and some others are for components only.
 This is clearly stated for each property or method concerned.---

 ## Property Index
 
    [**Analyze**](#Analyze)
  Returns the Analyze object associated to the current product.
 
    [**Definition**](#Definition)
  Returns or sets the product's definition.
 
    [**DescriptionInst**](#DescriptionInst)
  Returns or sets the product's description for a component product.
 
    [**DescriptionRef**](#DescriptionRef)
  Returns or sets the product's description for a reference product.
 
    [**Move**](#Move)
  Returns the product's move object.
 
    [**Nomenclature**](#Nomenclature)
  Returns or sets the product's nomenclature.
 
    [**Parameters**](#Parameters)
  Returns the collection object containing the product parameters.
 
    [**PartNumber**](#PartNumber)
  Returns or sets the product's part number.
 
    [**Position**](#Position)
  Returns the product's position object.
 
    [**Products**](#Products)
  Returns the collection of products contained in the current product.
 
    [**Publications**](#Publications)
  Returns the collection of publications managed by the product.
 
    [**ReferenceProduct**](#ReferenceProduct)
  Returns the Reference Product of this instance.
 
    [**Relations**](#Relations)
  Returns the collection object containing the product relations.
 
    [**Revision**](#Revision)
  Returns or sets the product's revision number.
 
    [**Source**](#Source)
  Returns or sets the product's source.
 
    [**UserRefProperties**](#UserRefProperties)
  Returns the collection object containing the product properties.

 ## Method Index
 
    [**ActivateDefaultShape**](#ActivateDefaultShape)
  Activate default shape.
 
    [**ActivateShape**](#ActivateShape)
  Activate one shape.
 
    [**AddMasterShapeRepresentation**](#AddMasterShapeRepresentation)
  Adds the master shape representation to the product.
 
    [**AddShapeRepresentation**](#AddShapeRepresentation)
  Adds a representation to the product with a specific behavior.
 
    [**ApplyWorkMode**](#ApplyWorkMode)
   Applies a new working mode.
 
    [**Connections**](#Connections)
  Returns the product's constraints.
 
    [**CreateReferenceFromName**](#CreateReferenceFromName)
  Creates a reference from a name.
 
    [**DesactivateDefaultShape**](#DesactivateDefaultShape)
  Deactivate default shape.
 
    [**DesactivateShape**](#DesactivateShape)
  Deactivate one shape.
 
    [**ExtractBOM**](#ExtractBOM)
  Extracts the product's contents as a bill of materials (BOM).
 
    [**GetActiveShapeName**](#GetActiveShapeName)
  Returns the name of the active shape.
 
    [**GetAllShapesNames**](#GetAllShapesNames)
   List the name of all shapes.
 
    [**GetDefaultShapeName**](#GetDefaultShapeName)
  Returns the default shape.
 
    [**GetMasterShapeRepresentation**](#GetMasterShapeRepresentation)
  Retrieves the product's master shape representation.
 
    [**GetMasterShapeRepresentationPathName**](#GetMasterShapeRepresentationPathName)
  Retrieves the product's master shape representation pathname.
 
    [**GetNumberOfShapes**](#GetNumberOfShapes)
   Returns the number of Shapes

    [**GetShapePathName**](#GetShapePathName)
  Returns the path name of a shape for a given shape name.
 
    [**GetShapeRepresentation**](#GetShapeRepresentation)
  Retrieves the product's  representation with the given parameters.
 
    [**GetTechnologicalObject**](#GetTechnologicalObject)
  Returns the product's applicative data which type is the given parameter.
 
    [**HasAMasterShapeRepresentation**](#HasAMasterShapeRepresentation)
  Returns whether the product has a master shape representation.
 
    [**HasShapeRepresentation**](#HasShapeRepresentation)
  Returns whether the product has a representation of the given name with a given behavior.
 
    [**RemoveMasterShapeRepresentation**](#RemoveMasterShapeRepresentation)
  Removes the master shape representation from the product.
 
    [**RemoveShapeRepresentation**](#RemoveShapeRepresentation)
  Removes a specific representation from the product.
 
    [**Update**](#Update)
  Updates the product.

 ## Properties   

 **Example:**
 The following example returns in params the parameters
 of the productRoot product from the productDoc product document:


 **Example:**
 The following example returns in rels the relations
 of the productRoot product from the productDoc product document:


 **Example:**
 The following example returns in UserProps the properties
 of the productRoot product from the productDoc product document:


 ## Methods   

   **Parameters:**

     ShapeName
              The name of the shape.

   **Parameters:**

     iShapePathName
      The path name where the master shape representation can be found

   Example:  


   **Parameters:**

     iShapePathName
      The path name where the representation can be found
 
     iShapeName
      The name that is given to the representation
   This name is a user free choice
 
     iRepBehavior
      The behavior of the added representation.
   It can take the values catRep3D if the representation is a 3D one,
   catRep2D if the representation is a 2D one,
   or catRepText if the representation is a text one.
 
     iContext
      A condition to specify if the added representation can be
   displayed with the representation of other products.

   Example:  


   **Parameters:**

     newMode
              The new working mode.

   **Parameters:**

     iLabel
      The path of the Brep element to use in the constraint.
   This path is passed as a character string comprising the component
   path from the root product to the component concerned, concatenated
   to the Brep element path in the product's representation.
   Components are separated using "/", and the product path is separated
   from the Brep using "/!". For separating parameter from product path use "\".

   **Returns:** 
    The created reference 
   Example:  


   **Parameters:**

     ShapeName
              The name of the shape.

   **Parameters:**

     iFileType
      Set this parameter to catFileTypeHTML to save to the html format.

   Set this parameter to catFileTypeTXT to save to the text format.

   The catFileTypeMotif should not be used.
 
     iFile
      File where the bill of material will be saved

   **Returns:** 
    oShapeName           The name of the active shape.

   **Returns:** 
    olistshape           The list of the names 
 The tab olistshape has to be allocated with a size given by GetNumberOfShapes.

   **Returns:** 
    oShapeName           The name of the default shape.

   **Parameters:**

     iLoadIfNecessary
      Parameter to set to True if the master shape representation
   should be loaded to determine if it exists, or to False otherwise.

   Example:  


   **Returns:** 
    oNbShapes           The number of Shapes.

   **Parameters:**

     iShapeName
      The name of the shape.

   **Returns:** 
    oShapePathName           The path name of the shape.

   **Parameters:**

     iLoadIfNecessary
      Parameter to set to True if the master shape representation
   should be loaded to determine if it exists, or to False otherwise.
 
     iShapeName
      The name of the representation of the product.
 
     iRepBehavior
      The behavior of the representation.
   It can take the values catRep3D if the representation is a 3D one,
   catRep2D if the representation is a 2D one,
   or catRepText if the representation is a text one.
 
     iContext
      A condition to specify if the representation is
   displayed with the representation of other products.

   Example:  


   **Parameters:**

     iApplicationType
      The type of applicative data searched.

   Example:  


 **True** if the product has a master shape representation. 

   Example:  


 **True** if the product has such a representation. 

   **Parameters:**

     iShapeName
      The name of the representation of the product.
 
     iRepBehavior
      The behavior of the representation.
   It can take the values catRep3D if the representation is a 3D one,
   catRep2D if the representation is a 2D one,
   or catRepText if the representation is a text one.
 
     iContext
      A condition to specify if the representation is
   displayed with the representation of other products.

   Example:  


   **Parameters:**

     iShapeName
      The name of the representation of the product.
 
     iRepBehavior
      The behavior of the representation.
   It can take the values catRep3D if the representation is a 3D one,
   catRep2D if the representation is a 2D one,
   or catRepText if the representation is a text one.
 
     iContext
      A condition to specify if the representation is
   displayed with the representation of other products.

   Example:  
