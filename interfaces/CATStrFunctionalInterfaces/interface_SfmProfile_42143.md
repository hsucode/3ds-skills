# SfmProfile (Object)

 Interface to manage the structure frame modeling member object
 **Role**:  Allows accessing and setting of member's data.  

   **See also:** 

---

 ## Property Index
 
    [**AnchorPoint**](#AnchorPoint)
  Returns or sets the member's anchor point.
 
    [**SectionName**](#SectionName)
  Returns or sets the member's section name.
 
    [**SplitProfiles**](#SplitProfiles)
  Returns the SplitProfiles.
 
    [**Support**](#Support)
  Returns the member's support.

 ## Method Index
 
    [**AddEndcut**](#AddEndcut)
  Creates Endcut on a SuperProfile.
 
    [**GetEndCoord**](#GetEndCoord)
  Retrieves the coordinates of the member's end extremity.
 
    [**GetEndcut**](#GetEndcut)
  Retrieves Existing Endcut on Profile.
 
    [**GetProfileLimit**](#GetProfileLimit)
  Returns the limit at an Extremity of a Profile.
 
    [**GetSectionAxis**](#GetSectionAxis)
  Retrieves the axis system of the section at a given location on the member's support.
 
    [**GetSlotsOnProfile**](#GetSlotsOnProfile)
  Retrieves Slots on Profile.
 
    [**GetStartCoord**](#GetStartCoord)
  Retrieves the coordinates of the member's start extremity.
 
    [**RemoveEndcut**](#RemoveEndcut)
  Removes Existing Endcut on Profile.
 
    [**Run**](#Run)
  Compute the member's result.
 
    [**SetProfileLimit**](#SetProfileLimit)
  Sets the limit at an Extremity of a Profile.

 ## Properties   

 ## Methods   

   **Parameters:**

     iExtremityIndex
    [in]     The extremity on which endcut is to be applied(1-Start,2-End).
 
     iEndcutType
    [in]   The type of Endcut(Snipe,Trim,Weld).
 
     iEndcutName
    [in]   Name of the Endcut.
 
     iListContext
    [in]   Context inputs for contextual endcuts or cutbacks.Not required for Custom.
 
     iListParameters
    [in]   The list of Parameters.
 
     oSfmProfileEndCut
    [out]   The created Endcut.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example creates a new contextual endcut on Stiifener Start extremity.


   **Parameters:**

     iExtremityIndex
    [in]      Extremity of Profile(1-Start,2-End).
 
     oSfmEndcut
    [out]      Retrieved Endcut.

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example gets the Existing Endcut.


   **Parameters:**

     iExtremityIndex
    [in]   Extremity of Profile(1-Start,2-End).
 
     oLimit
    [out]      Existing Limit.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example retrieves the Start Limit of a Stiffener.


   **Parameters:**

     oSfmSlots
    [out]      Slots.

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example gets the Slots.


   **Parameters:**

     iExtremityIndex
    [in]      Extremity of Profile(1-Start,2-End).

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This example removes the Existing Endcut.


   **Parameters:**

     iExtremityIndex
    [in]   Extremity of Profile(1-Start,2-End).
 
     iLimit
    [in]      New Limit to add.

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example sets the limit at the Extremity.


---
