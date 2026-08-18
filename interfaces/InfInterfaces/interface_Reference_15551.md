# Reference (Object)

*** Represents an object pointing to another object.***  

 This other object can be either a wireframe  object such as a plane or a line, or a boundary
 representation object such as a face, a vertex or an edge.
 It may be, in particular, a 
 object. References are created using appropriate methods for parts.
 They are then passed to an object to enable associativity with the
 referenced object.
---

 ## Property Index
 
    [**DisplayName**](#DisplayName)
  Returns the name of the referenced object.

 ## Method Index
 
    [**ComposeWith**](#ComposeWith)
  Composes a reference with another reference thus creating a new
 composite reference.

 ## Properties   

 **Example:**
 The following example returns in StrName the displayable
 name of reference FirstRef:


 ## Methods   

   **Parameters:**

     iReference
      The reference to be composed with the current reference.

 **Example:**
 The following example returns in CompositeRef
 the reference resulting
 from the composition of the FirstRef 
 and SecondRef references.


---
