# SchNetworkAnalysis (Object)

***  Represents a schematic network.***  

---

 ## Method Index
 
    [**FindPaths**](#FindPaths)
  Given a start and end object in the network, this method returns
 a list of network objects each representing a path connecting the
 the 2 input objects.
 
    [**ListExtremityObjects**](#ListExtremityObjects)
  List the extremity objects of the network.
 
    [**ListNetworkObjects**](#ListNetworkObjects)
  List the connected objects in the network.

 ## Methods   

   **Parameters:**

     iFromObject
      The connectable to start from.
 
     iToObject
      The connectable to finish at.
 
     oLNetworks
      Pointer to a list of networks.
   (Members are CATISchNetworkAnalysis interface pointers).

   Example:  


   **Parameters:**

     oLExtremityObjs
      Pointer to a list of extremity objects of the network 
    (Members are CATISchAppConnectable interface pointers).

   Example:  


   **Parameters:**

     oLNetworkObjs
      Pointer to a list of all connected objects in the network.
   (Members are CATISchAppConnectable interface pointers)

   Example:  


---
