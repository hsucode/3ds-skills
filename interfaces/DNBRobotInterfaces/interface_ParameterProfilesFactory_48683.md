# ParameterProfilesFactory (Object)

 Interface to manage an user-defined applicative parameter profile(s)
 defined on a robot controller.  

 **Role**: This interface allows the end-user to handle Applicative
 parameter profiles on a robot controller. It works on both:

- robots created using V5 mechanisms
- robots imported from DENEB D5

 Applicative profiles are defined using a **Feature Dictionary Editor**
 application. The application will save CATFct files that must be
 referenced with a file **Profile.xml**, referenced through the
 environment variable **CATDisciplinePath**. For more information,
 please refer to the **Device Building** product documentation in the
 **Advanced Tasks** section on the setup.

 To get a handle on the robot, the product must be the assembly node 
 representing the robot (the one with a robot icon).

The following code snippet shows how to retrieve the handle on the factory.


---

 ## Method Index
 
    [**CreateProfileInstance**](#CreateProfileInstance)
    Instantiates a particular profile type.
 
    [**DeleteProfileInstance**](#DeleteProfileInstance)
    Deletes a particular profile instance 

    [**GetAllProfileInstances**](#GetAllProfileInstances)
    Gets the array of all the handles of the profile instances (belonging to all profile types)

    [**GetProfileInstance**](#GetProfileInstance)
    Gets the handle to the profile instance against the instance name

    [**GetProfileInstances**](#GetProfileInstances)
    Gets the array of handles of the profile instances belonging to a particular profile type

 ## Methods   

   **Parameters:**

     iProfileType
        Profile type name for which the instance has to be created (input)
   
     iInstanceName
        Desired instance name for the instance to be created( input)
   
     oAppParameterProfile
        Handle to the profile instance thus created (output)

   Example:  


   **Parameters:**

     ioParameterProfile
        Handle to the profile instance which should be deleted( input)

   Example:  


   **Parameters:**

     oAllInstancesOnProduct
        The array of all the handles to all the profile instances of all the profile types(output)

   Example:  


   **Parameters:**

     iInstanceName
        The name of the profile instance(input)
   
     oProfileInstance
        Handle to the profile instance which has the above name( output)

   Example:  


   **Parameters:**

     iProfileType
        The Profile Type (input)
   
     oProfiles
        The array of handles to the profile instances of the type specified above(output)

   Example:  


---
