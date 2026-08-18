# CD5SaveItem (Object)

*** Represents a save object which user is trying to save.***  

Various properties on the object help the end-user to customize each object individually.

   Example:  

 
   **See also:** 

---

 ## Property Index
 
    [**CD5ID**](#CD5ID)
  Returns (gets) the CD5ID for a save item.
 
    [**DerivedOutputs**](#DerivedOutputs)
  Returns (gets) or sets the Derived Outputs for a save item.
 
    [**Included**](#Included)
  Returns (gets) or sets whether item should be included in the Save Operation.
 
    [**NextRevision**](#NextRevision)
   Returns the next combined revision and version string for this CD5SaveItem.
 
    [**ObjectName**](#ObjectName)
  Returns (gets) or sets the value of the ENOVIA Object Name.
 
    [**PossibleDerivedOutputs**](#PossibleDerivedOutputs)
  Returns (gets) the possible Derived Outputs for a save item.
 
    [**PossibleTypes**](#PossibleTypes)
  Returns (gets) the possible Types for a save item.
 
    [**Revision**](#Revision)
   Returns or sets the target revision of the CD5SaveItem for the Save Operation.
 
    [**Status**](#Status)
  Returns (gets) the Save status of the item.
 
    [**Type**](#Type)
  Returns (gets) or sets the Type of the item.

 ## Properties   

 **Note:**
  As revision part of the string cannot contain �.� character, given string may be truncated up to the first  �.� character� before being appended with appropriate version number.   
(ex: MyItem.Revision = �AA.BB� => property is set to �AA.0�)
  It is advised to read the Revision property after it has been set as the current value may not match what has been set.
  Changing the CD5SaveOperation.CreateVersion value may affect the version part of this property.

   Example:  
