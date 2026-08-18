# SWKErgoLiftLower (Object)

***  This interface deals the lift/lower ergonomic analysis.***  

---

 ## Property Index
 
    [**Coupling**](#Coupling)
  Returns or sets the coupling condition for the lift/lower analysis.
 
    [**Duration**](#Duration)
  Returns or sets the lift duration.
 
    [**Frequency**](#Frequency)
  Returns or sets the lift frequecy.
 
    [**GuideLine**](#GuideLine)
  Returns or sets the guideline for the lift/lower analysis.
 
    [**NIOSH_ActionLimit**](#NIOSH_ActionLimit)
  This field is set to a valid value for the **NIOSH 1981**
 analysis only  
.
 
    [**NIOSH_AngleOfAsymmetryFinal**](#NIOSH_AngleOfAsymmetryFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_AngleOfAsymmetryInitial**](#NIOSH_AngleOfAsymmetryInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_AsymmetricMultiplierFinal**](#NIOSH_AsymmetricMultiplierFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_AsymmetricMultiplierInitial**](#NIOSH_AsymmetricMultiplierInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_CouplingMultiplierFinal**](#NIOSH_CouplingMultiplierFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_CouplingMultiplierInitial**](#NIOSH_CouplingMultiplierInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_DistanceMultiplier**](#NIOSH_DistanceMultiplier)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_FrequencyMultiplier**](#NIOSH_FrequencyMultiplier)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_HorizontalLocationFinal**](#NIOSH_HorizontalLocationFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_HorizontalLocationInitial**](#NIOSH_HorizontalLocationInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_HorizontalMultiplierFinal**](#NIOSH_HorizontalMultiplierFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_HorizontalMultiplierInitial**](#NIOSH_HorizontalMultiplierInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_LIFinal**](#NIOSH_LIFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_LIInitial**](#NIOSH_LIInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_LoadConstant**](#NIOSH_LoadConstant)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_MaximumPermLimit**](#NIOSH_MaximumPermLimit)
  This field is set to a valid value for the **NIOSH 1981**
  analysis only.
 
    [**NIOSH_RWLFinal**](#NIOSH_RWLFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_RWLInitial**](#NIOSH_RWLInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_TravelDistance**](#NIOSH_TravelDistance)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_VerticalLocationFinal**](#NIOSH_VerticalLocationFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_VerticalLocationInitial**](#NIOSH_VerticalLocationInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_VerticalMultiplierFinal**](#NIOSH_VerticalMultiplierFinal)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**NIOSH_VerticalMultiplierInitial**](#NIOSH_VerticalMultiplierInitial)
  This field is set to a valid value for the **NIOSH 1991** analysis
 only.
 
    [**ObjectWeight**](#ObjectWeight)
  Returns or sets the weight of the object being lifted.
 
    [**Population**](#Population)
  Returns or sets the percentage of the population that should be able to
 perform the lift/lower task safely.
 
    [**Snook_MaximumWeight**](#Snook_MaximumWeight)
  This field is set to a valid value for the **Snook/Ciriello 1991**
 analysis only.
 
    [**WarningMessage**](#WarningMessage)
  Returnes an eventual warning message generated along with the study.

 ## Method Index
 
    [**SaveFinalPosture**](#SaveFinalPosture)
  Saves the current posture of the mankin as the final posture
 for the lift/lower analysis.
 
    [**SaveInitialPosture**](#SaveInitialPosture)
  Saves the current posture of the mankin as the initial posture
 for the lift/lower analysis.

 ## Properties   

 **N.B.**: This coupling condition must be set before attempting  

 to retrive any output value from the study, if the input gudeline is  

 "NIOSH1991".  Failure to do so will result in  

 invalid output values.

 **N.B.**: This guideline must be set before attempting  

 to retrive any output value from the study, otherwise these outputs will  

 have invalid values.

 ## Methods   
