# VarRadEdgeFillet (Object)

*** Represents the edge fillet shape with a variable radius.***  

 The resulting shape is made up of
 edges fillets controlled by couples of radius/vertex.---

 ## Property Index
 
    [**BitangencyType**](#BitangencyType)
  Returns or set the fillet bitangency type.
 
    [**EdgesToFillet**](#EdgesToFillet)
  Returns the collection of edges to be filleted.
 
    [**FilletSpine**](#FilletSpine)
  Returns or set the spine for circle bitangency fillet.
 
    [**FilletVariation**](#FilletVariation)
  Returns or sets the edge fillet radius variation mode.
 
    [**ImposedVertices**](#ImposedVertices)
  Returns the collection of vertices where a radius has been imposed.

 ## Method Index
 
    [**AddEdgeToFillet**](#AddEdgeToFillet)
  Adds a new edge to the variable radius edge fillet.
 
    [**AddImposedVertex**](#AddImposedVertex)
  Adds a new control couple.
 
    [**ImposedVertexRadius**](#ImposedVertexRadius)
  Returns the fillet radius on an imposed vertex.
 
    [**WithdrawEdgeToFillet**](#WithdrawEdgeToFillet)
  Withdraws an edge from the variable radius edge fillet.
 
    [**WithdrawImposedVertex**](#WithdrawImposedVertex)
  Withdraws a control couple.

 ## Properties   

   **Parameters:**

     iType
      The type used to perform the fillet :
   catSphereBitangencyType or catCircleBitangencyType

 **Example:**
 The following example returns in edges
 the edges to fillet of
 variable radius edge filletfirstVarEdgeFillet:


   **Parameters:**

     iSpin
      The spine to be used for a circle bitangency fillet

 **Example:**
 The following example returns in mode the radius variation
 mode of the variable radius edge filletfirstVarEdgeFillet,
 and then sets it to CATLinearFilletVariation
 so that the radius variation is linear between two control vertices:


 **Example:**
 The following example returns in vertices
 the collection of imposed vertices of the
 variable radius edge filletfirstVarEdgeFillet:


 ## Methods   

   **Parameters:**

     iEdge
      The edge to be filleted  

 The following 

 object is supported:  
. 
     iRadius
      The radius to impose along the edge.
   This radius is imposed at both end points of the edge.

 **Example:**
 The following example adds the new edge edge
 to be filleted to the
 variable radius edge fillet firstVarEdgeFillet:


   **Parameters:**

     iVertex
      The vertex where to impose the radius
 
     iRadius
      The radius to impose at the given vertex

 **Example:**
 The following example adds a new control couple (vertex, radius) to
 the variable radius edge fillet firstVarEdgeFillet set
 with the vertex vertex and a radius of 50.


   **Parameters:**

     iImposedVertex
      The vertex where to retrieve the fillet radius

   **Returns:** 
     The fillet radius 
 **Example:**
 The following example returns in radius
 the fillet radius of the
 variable radius edge fillet firstVarEdgeFillet
 at the vertex vertex:


   **Parameters:**

     iEdge
      The edge to be withdrawn  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws the edge edge
 from those to be filleted of the
 variable radius edge fillet firstVarEdgeFillet:


   **Parameters:**

     iVertex
      The vertex where the radius is imposed

 **Example:**
 The following example withdraws the imposed radius on the vertex
 vertex for the variable radius edge fillet
 firstVarEdgeFillet:


---
