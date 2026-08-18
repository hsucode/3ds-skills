# Dressup (Object)

***  Interface to access the Dressup object.***  

---

 ## Property Index
 
    [**Context**](#Context)
   Returns the context product on which the mechanism is defined.
 
    [**Mechanism**](#Mechanism)
   Returns the mechanism on which a dressup is applied.

 ## Method Index
 
    [**Attach**](#Attach)
   Attaches a given product to a link of the mechanism pointed by the dressup.
 
    [**Detach**](#Detach)
   Detaches an attached product from its link.
 
    [**ListAttached**](#ListAttached)
   Returns the list of products attached to a given link.

 ## Properties   

   **Returns:** 
       The dressup mechanism's context
 
    **Example:**
    
    This example sets in MecaContext the context product of MyDressup.


   **Returns:** 
       The dressup's mechanism
 
  **Example:**
  
  This example sets in Meca the mechanism of MyDressup.


 ## Methods   

   **Parameters:**

     iLink
       The link (Product) on which the attachment should be done. 
    It should be a product that belongs to the mechanism pointed by the dressup, 
    otherwise the method will fail.
 
     iAttachedProd
       The Product that will be attached to the link. This product should not be a product  
    that is already attached by another link, otherwise the method will fail.

   **Returns:** 
       Nothing
 
    **Example:**
    
    This example attaches inside MyDressup, Link1 as mechanism's part to Product1.


   **Parameters:**

     iAttachedProd
       The Product that will be detached. It should be a product that is currently 
    attached in the dressup, otherwise the method will fail.

   **Returns:** 
       Nothing
 
    **Example:** 
    
    This example detaches Product1 previously attached to a mechanism's part
    inside MyDressup.  


   **Parameters:**

     iLink
    The Product on which the returned product list is attached to.

   **Returns:** 
       The Product list that is attached to iLink.
 
    **Example:**
    
    The following example loops for all the products attached to Link1. 


---
