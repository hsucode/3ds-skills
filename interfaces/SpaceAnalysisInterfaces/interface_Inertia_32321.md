# Inertia (Object)

***   Represents the Inertia object.***  

 The Inertia object can be associated with any relevant object of a document
 in order to get or compute its inertia data. It takes into account all bodies of a part.
 This version allows you to compute the following data:
 
 mass
 density
 position of the center of gravity
 inertia matrix
 principal axes
 principal moments
 
 of a product.
 The units are:
 
 Kilogram (Kg) for Mass
 Square meter (M^2) for Wet Area
 Cubic meter (M^3) for Volume
 Meter (M) for Position
 Square Kilogram meter ((KgM)^2) for Inertia Matrix and Principal Moments
 Kilogram per cubic meter (Kg/M^3) for Density
 
 The method GetTechnologicalObject("Inertia") on the product to analyze, allows you to retrieve this object.---

 ## Property Index
 
    [**Density**](#Density)
  Returns or sets the density for the computation.
 
    [**GranularityMode**](#GranularityMode)
  Returns or sets the Granularity Mode for Inertia Computation.
 
    [**Mass**](#Mass)
  Returns the mass.

 ## Method Index
 
    [**GetCOGPosition**](#GetCOGPosition)
  Retrieves the position of the center of gravity.
 
    [**GetInertiaMatrix**](#GetInertiaMatrix)
  Retrieves the matrix of inertia.
 
    [**GetPrincipalAxes**](#GetPrincipalAxes)
  Retrieves the the principal axes of inertia.
 
    [**GetPrincipalMoments**](#GetPrincipalMoments)
  Retrieves the principal moments of inertia.

 ## Properties   

 ## Methods   

   **Parameters:**

     oCoordinates
       The position of the center of gravity with respect to the product coordinate system:
    
    oCoordinates(0) is the X coordinate
    oCoordinates(1) is the Y coordinate
    oCoordinates(2) is the Z coordinate

   Example:  


   **Parameters:**

     oMatrix
       The matrix of inertia array:
    
    oMatrix(0) is the Ixx component
    oMatrix(1) is the Ixy component
    oMatrix(2) is the Ixz component
    oMatrix(3) is the Iyx component
    oMatrix(4) is the Iyy component
    oMatrix(5) is the Iyz component
    oMatrix(6) is the Izx component
    oMatrix(7) is the Izy component
    oMatrix(8) is the Izz component

   Example:  


   **Parameters:**

     oComponents
       The principal axes of inertia array (A1, A2 and A3 are the principal axes of inertia):
    
    oComponents(0) is the A1x component
    oComponents(1) is the A2x component
    oComponents(2) is the A3x component
    oComponents(3) is the A1y component
    oComponents(4) is the A2y component
    oComponents(5) is the A3y component
    oComponents(6) is the A1z component
    oComponents(7) is the A2z component
    oComponents(8) is the A3z component

   Example:  


   **Parameters:**

     oValues
       The principal moments of inertia array:
    
    oValues(0) is the M1 value with respect to the first principal exes of inertia
    oValues(1) is the M2 value with respect to the second principal exes of inertia
    oValues(2) is the M3 value with respect to the third principal exes of inertia

   Example:  


---
