# NavigatorWorkbench (Object)

***   The object to manage all DMU Navigator entities.***  

 This version allows to manage groups and annotated views.---

 ## Property Index
 
    [**AnnotatedViews**](#AnnotatedViews)
  Returns the AnnotatedViews collection.
 
    [**DMUDataFlow**](#DMUDataFlow)
  Returns the DMU DataFlow object.
 
    [**Groups**](#Groups)
  Returns the Groups collection.
 
    [**Hyperlinks**](#Hyperlinks)
  Returns the Hyperlinks collection.
 
    [**Marker3Ds**](#Marker3Ds)
  Returns the Marker3Ds collection.

 ## Method Index
 
    [**AdvancedView**](#AdvancedView)
  Applies the annotated view to the current viewer.
 
    [**GetOrder**](#GetOrder)
  Returns the order of an object.
 
    [**SetOrder**](#SetOrder)
  Sets the order of an object.
 
    [**View**](#View)
  Applies the annotated view to the current viewer.

 ## Properties   

 ## Methods   

   **Parameters:**

     iAnnotatedView
       The annotated view to apply.
 
     iViewOptions
       The option to launch the annotated view command, possible values are
    
    CatAnnotatedViewCmdOption_NoToolbar   : No Toolbar for annotation creation
    CatAnnotatedViewCmdOption_NoAnimation : No Animation when applying the view

   Example:  


   **Parameters:**

     iObject
       The object whose rank has to be returned.
 
     oCurrentRank
       The current rank of the object (from 1 to n the number of objects in the collection).

   Example:  


   **Parameters:**

     iObject
       The object whose rank has to be modified.
 
     iNewRank
       The new rank of the object (from 1 to n the number of objects in the collection).

   Example:  


   **Parameters:**

     iAnnotatedView
       The annotated view to apply.

   Example:  


---
