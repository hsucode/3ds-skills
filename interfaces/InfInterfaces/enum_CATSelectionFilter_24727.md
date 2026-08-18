# CATSelectionFilter (Enumeration)

*** Values to use as selection filter.***  

 **Role**: Values which can be given as filter to ,  
, 
  or 
, beside the automation object names. 

   **Values:**

     ZeroDim
      Topological 0-D entity (such as a 

 )  
     MonoDim
      Topological 1-D entity which cannot be infinite (such as a 
   
 )  
     MonoDimInfinite
      Topological 1-D entity which may be infinite, such as a 
   (not infinite) or a 
 for which a call to 
   would give 1, 2 or 3 (infinite)
 
     RectilinearMonoDim
      1-D entity which cannot be infinite, the entity having a rectilinear geometry
 
     RectilinearMonoDimInfinite
      1-D entity which may be infinite, the entity having a rectilinear geometry 
 
     BiDim
      Topological 2-D entity which cannot be infinite (such as a 
   
 )  
     BiDimInfinite
      Topological 2-D entity which may be infinite, such as a 
    (non infinite) or a 
 (infinite) 
     PlanarBiDim
      2-D entity which cannot be infinite, the entity having a planar geometry
 
     PlanarBiDimInfinite
      2-D entity having a planar geometry
 
     CylindricalBiDim
      2-D entity which cannot be infinite, the entity having a cylindrical geometry
 
     TriDim
      Topological 3-D entity (such as a 
 )
