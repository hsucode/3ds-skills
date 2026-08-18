# AnalysisColorMap (Object)

*** Represents the Color Map Object of the post-processing Image Object.***  

---

 ## Property Index
 
    [**DiscreteMode**](#DiscreteMode)
  Gets the Discrete mode for the Color Map 

    [**DistributionMode**](#DistributionMode)
  Gets the Distribution Mode for the Color Map

    [**ImposedMaxValue**](#ImposedMaxValue)
  Gets the Imposed Maximum value for the Color Map 

    [**ImposedMinValue**](#ImposedMinValue)
  Gets the Imposed Minimum value for the Color Map 

    [**InverseMode**](#InverseMode)
  Gets the Inverse mode for the Color Map 

    [**NbColors**](#NbColors)
  Gets the Number of colors for the Color Map 

    [**SmoothMode**](#SmoothMode)
  Gets the Smooth mode for the Color Map 

 ## Method Index
 
    [**GetDistributionValue**](#GetDistributionValue)
  Gets the Value for the Distribution of Color Map 

    [**SetDistributionValue**](#SetDistributionValue)
  Sets the Value for the Distribution of Color Map 

    [**Update**](#Update)
  Updates the visualization of the color map.

 ## Properties   

   **Parameters:**

     oDiscreteMode
    Output Boolean for the Discrete Mode

 True	: indicates that Discrete mode is enabled for the color map.
 False: indicates that Discrete mode is disabled for the color map.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     oDistMode
    Returns the Distribution Mode (ColorMap type)
 SPM_LINEAR		: For Linear Distribution Mode
 SPM_HISTOGRAM	: For Histogram Distribution Mode
 SPM_LOG			: For Logarithmic Distribution Mode

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     oMaxValue
    Returns Imposed Maximum value
 Returned value will be in CATIA Units.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     oMinValue
    Returns imposed minimum value
 Returned value will be in CATIA Units.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     oInverseMode
    Output Boolean for the Inverse Mode

 True	: indicates that Inverse mode is enabled for the color map.
 False: indicates that Inverse mode is disabled for the color map.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     oNbColors
    returns number of colors as output from the color map.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     oSmoothMode
    Output Boolean for the Smooth Mode

 True	: indicates that Smooth mode is enabled for the color map.
 False: indicates that Smooth mode is disabled for the color map.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


 ## Methods   

   **Parameters:**

     indexValue
    The index whose Value we get.
 This integer should be greater than 0 and less than NbColors.
 Else Method Fails.

     oModeValue
    Returns the value @param indexValue
 Returned value will be in CATIA Units.

 This Method Returns E_FAIL if the Parent Image is not uptodate.

   Example:  


   **Parameters:**

     indexValue
    The index whose Value will be set.
 This integer should be greater than 0 and less than NbColors.
 Else Method Fails.

     iModeValue
    The Value to be set.
 This value should be in between Computed/Imposed Min/Max values. Else Method Fails.
 In addition if @param iSmootheningFlag is False, this value should be in between the immediate lower and upper values.
 Else Method Fails.
 Value has to be provided in CATIA Units.

     iSmootheningFlag
    if True: Does either upper or lower smoothening of values.
 if False: Does not smoothen values. But sets only the given index value.

 This Method Returns E_FAIL if Color Map is Discrete.

   Example:  
