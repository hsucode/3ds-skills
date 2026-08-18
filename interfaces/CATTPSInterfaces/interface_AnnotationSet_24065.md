# AnnotationSet (Object)

*** Interface for the TPS Set of objects.***  

---

 ## Property Index
 
    [**ActiveView**](#ActiveView)
  Gets or Sets Annotation Set ActiveView.
 
    [**AnEmptyAnnotationsList**](#AnEmptyAnnotationsList)
  Retrieves an empty Annotations'Collection.
 
    [**AnnotationFactory**](#AnnotationFactory)
  Obtain the factory to create annotations.
 
    [**AnnotationFactory2**](#AnnotationFactory2)
  Obtain the factory to create annotations.
 
    [**AnnotationSetType**](#AnnotationSetType)
  Get the annotation Set type.
 
    [**Annotations**](#Annotations)
  Retrieves the TPS components of the set.
 
    [**CaptureFactory**](#CaptureFactory)
  Obtain the factory to create Capture.
 
    [**Captures**](#Captures)
  Retrieves all the Captures that belong to the set.
 
    [**KindOfSet**](#KindOfSet)
  Give the kind of set (Part, Product.
 
    [**Standard**](#Standard)
  Retrieves the Parent Standard defined at set creation.
 
    [**SwitchOn**](#SwitchOn)
  Gets or Sets Annotation Set Visualization.
 
    [**TPSViewFactory**](#TPSViewFactory)
  Obtain the factory to create TPS Views.
 
    [**TPSViews**](#TPSViews)
  Retrieves all the TPSViews that belong to the set.

 ## Method Index
 
    [**ApplyViewReUseWhenCopySetTo**](#ApplyViewReUseWhenCopySetTo)
  Register for next call to either GlobalCopySetTo and like methods.
 
    [**GlobalCopySetTo**](#GlobalCopySetTo)
  Copies the entire or a subpart of a part level Annotation Set into a destination CATPart

    [**GlobalCopySetToWithTransformation**](#GlobalCopySetToWithTransformation)
  Copies the entire Annotation Set into a destination CATPart

 ## Properties   

   **Parameters:**

     oView
        Value of CATIATPSView.

   **Parameters:**

     oAnnots
        Empty Annotations' Collection.

   **Parameters:**

     oAFact
        Annotations' factory.

   **Parameters:**

     oAFact
        Annotations' factory.

   **Parameters:**

     oAnnotationSetType
         Value of Set Type.

   **Parameters:**

     oAnnots
        Collection of returned component.

   **Parameters:**

     opiCapFact
        Capture factory.

   **Parameters:**

     oCaptures
        Collection of returned Captures.

   **Parameters:**

     oKindOfSet
        It could be : Part
                   Product
                   Product_TP
                   Process_BB
                   Cgr
                   Cgr_TP.

   **Parameters:**

     oStandard
        Name of the Parent Standard applied for all TPS in the set.
     The Parent Standard is the international standard on which 
     Standard File is based on. It can only be ISO, ANSI and JIS.
     (ANSI stands for ASME).

   **Parameters:**

     oDisplay
        Value of visualisation mode.

   **Parameters:**

     oTPSViewFact
        TPS Views' factory.

   **Parameters:**

     oViews
        Collection of returned views.

 ## Methods   

   **See also:** 
   CATIAAnnotationSet#GlobalCopySetTo or CATIAAnnotationSet, they are
 placed in existing Views.
 This call sets an option valid for the next import run only; in other words, 
 this option is reset at the end of import.
 When activated, this option will not break the import processing; if no View
 in target set can receive a candidate FTA entity resulting from the import, 
 regular handling is carried on

   **Parameters:**

     iDestinationPart
        destination CATPart.
   
     oMessage
        result of datums merge.

   **Parameters:**

     iDestinationPart
        destination CATPart.
   
     iTransfo
        Optional argument. Transformation matrix to apply to FTA features during copy.
     The transformation is also used for retrieving in the destination CATPart the geometrical elements the FTA
     features are rerouted on.
     Transformation matrix is composed by a matrix3x3 and a translation vector:
         [[a11    a12    a13
            a21    a22    a23
            a31    a32    a33]
            [u1      u2      u3]]

     a11 is in iTransfo(0)
     a12 is in iTransfo(1)
     a13 is in iTransfo(2)
     a21 is in iTransfo(3)
     a22 is in iTransfo(4)
     a23 is in iTransfo(5)
     a31 is in iTransfo(6)
     a32 is in iTransfo(7)
     a33 is in iTransfo(8)
      u1  is in iTransfo(9)
      u2 is in iTransfo(10)
      u3 is in iTransfo(11)

     oMessage
        result of datums merge.

---
