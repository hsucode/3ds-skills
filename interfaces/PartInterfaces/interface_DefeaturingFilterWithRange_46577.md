# DefeaturingFilterWithRange (Object)

*** Represents the base object for defeaturing filters which uses range(s) of values***  

---

 ## Method Index
 
    [**getMaximumActivity**](#getMaximumActivity)
  
    [**getMaximumAngle**](#getMaximumAngle)
  
    [**getMaximumLength**](#getMaximumLength)
  
    [**getMaximumValue**](#getMaximumValue)
  
    [**getMinimumActivity**](#getMinimumActivity)
  Returns the minimum or maximum value activity of the filter for the given range id.
 
    [**getMinimumAngle**](#getMinimumAngle)
  
    [**getMinimumLength**](#getMinimumLength)
  
    [**getMinimumValue**](#getMinimumValue)
  Returns the minimum or maximum value of the filter for the given range id, if defined and active.
 
    [**setMaximumActivity**](#setMaximumActivity)
  
    [**setMaximumValue**](#setMaximumValue)
  
    [**setMinimumActivity**](#setMinimumActivity)
  Sets the defeaturing minimum or maximum value activity of the filter for the given range id.
 
    [**setMinimumValue**](#setMinimumValue)
  Sets the minimum or maximum value of the filter for the given range id.

 ## Methods   

   **Parameters:**

     iRangeId
      The identificator of the range on which the minimum/maximum should be read
     - if iRangeId is empty or equal to "Default", takes the default range as defined by the filter ("RibbonRadius" for FilletFilter, "MainDiameter" for HoleFilter)
     - else iRangeId should be chosen among:
           * {"RibbonRadius","RibbonAngle","RibbonLength"} for FilletFilter
           * {"MainDiameter"} for HoleFilter
           * any defined and supported range id in case of a user-defined filter

   **Returns:** 
    oValue   The filter minimum/maximum activity for the specified range
 
 **Example:**
 The following example returns in theMinActivity the minimum value activity of filter myFilter for the range myRange:


   **Parameters:**

     iRangeId
      The identificator of the range on which the minimum/maximum should be read
     - if iRangeId is empty or equal to "Default", takes the default range as defined by the filter ("RibbonRadius" for FilletFilter, "MainDiameter" for HoleFilter)
     - else iRangeId should be chosen among:
           * {"RibbonRadius","RibbonAngle","RibbonLength"} for FilletFilter
           * {"MainDiameter"} for HoleFilter
           * any defined and supported range id in case of a user-defined filter

   **Returns:** 
    oValue   The filter minimum/maximum value for the specified range if defined and active
   ELSE the method FAILS (to avoid this, getMinimumValueActivity/getMaximumValueActivity can be called prior to calling getMinimumValue/getMaximumValue)
   Signature with double works for angles as well as for lengthes / EXPRESSED in MODEL UNIT (mm/deg)
   Signatures with CATIALength or CATIAAngle must be used with care and will fail if the range nature and the expected type are incompatible
 
 **Example:**
 The following example returns in theMinValue the minimum value of filter myFilter for the range myRange:

 The following example returns in theMinAngle the minimum value as an angle of filter myFilter for the range myRange:

 The following example returns in theMaxLength the maximum value as a length of filter myFilter for the range myRange:


   **Parameters:**

     iRangeId
      The identificator of the range on which the minimum/maximum should be read
     - if iRangeId is empty or equal to "Default", takes the default range as defined by the filter ("RibbonRadius" for FilletFilter, "MainDiameter" for HoleFilter)
     - else iRangeId should be chosen among:
           * {"RibbonRadius","RibbonAngle","RibbonLength"} for FilletFilter
           * {"MainDiameter"} for HoleFilter
           * any defined and supported range id in case of a user-defined filter
 
     iValue
      The filter minimum/maximum activity for the specified range
 
 **Example:**
 The two following examples set theMaxActivity as the maximum value activity of filter myFilter for the range myRange:


   **Parameters:**

     iRangeId
      The identificator of the range on which the minimum/maximum should be read
     - if iRangeId is empty or equal to "Default", takes the default range as defined by the filter ("RibbonRadius" for FilletFilter, "MainDiameter" for HoleFilter)
     - else iRangeId should be chosen among:
           * {"RibbonRadius","RibbonAngle","RibbonLength"} for FilletFilter
           * {"MainDiameter"} for HoleFilter
           * any defined and supported range id in case of a user-defined filter
 
     iValue
      The filter minimum/maximum value for the specified range / MUST BE EXPRESSED in MODEL UNIT (mm/deg)
   iValue must be consistent with the other value if defined and active
       - new minimum iValue must be smaller than existing active maximum value if any 
       - new maximum iValue must be larger than existing active minimum value if any 
   ELSE the method FAILS
 
 **Example:**
 The two following examples set theMaxValue as the maximum value of filter myFilter for the range myRange:


---
