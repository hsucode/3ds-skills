# ParameterProfiles (Object)

*** Interface to manage an user-defined applicative parameter profile.***  

 **Role**: This interface allows the end-user to handle Applicative
 parameter profiles attributes. To create them, please refer to
 .

 Applicative profiles are defined using a **Feature Dictionary Editor**
 application. The name of the attributes don't change after the CATFct
 file has been defined. End-user must know what the name of the attributes 
 are.

 To get a handle on the robot, the product must be the assembly node 
 representing the robot (the one with a robot icon).

The following code can be used to retrieve a handle on a profile


---

 ## Method Index
 
    [**GetAttributeValue**](#GetAttributeValue)
    Gets the attribute value for the attribute mentioned

    [**GetName**](#GetName)
    Gets the new name for the Profile instance

    [**SetAttributeValue**](#SetAttributeValue)
    Sets a new attribute value for the attribute mentioned

    [**SetName**](#SetName)
    Sets a new name for the Profile instance

 ## Methods   

   **Parameters:**

     iAttributeName
        Name of the attribute for which the value has to be set (input)
   
     oEncapsulatedAttributeValue
        Value of the attribute encapsulated as a CATBSTR string (output)

   Example:  


   **Parameters:**

     oInstanceName
        Name of the Profile instance (output)

   Example:  


   **Parameters:**

     iAttributeName
        Name of the attribute for which the value has to be set (input)
   
     iEncapsulatedAttributeValue
        Value of the attribute encapsulated as a CATBSTR string (input)

   Example:  


   **Parameters:**

     iNewInstanceName
        New name of the Profile instance (input)

   Example:  


---
