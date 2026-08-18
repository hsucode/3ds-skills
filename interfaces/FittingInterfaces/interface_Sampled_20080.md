# Sampled (Object)

***   The interface to access a CATIASampled based object.***  

  The Sampled class 
 defines characteristics for simulatable tasks within DMU Fitting.  CATIASampled
 is the parent class for tracks.  Key samples are recorded (as shots or CATIAShots)
 for an object and then during simulation the object is interpolated with these 
 shots over time.---

 ## Property Index
 
    [**Interpolater**](#Interpolater)
  Retrieves/sets the sampled's interpolater.
 
    [**Object**](#Object)
  Returns or sets the Sampled object.
 
    [**Scaling**](#Scaling)
  Returns or sets the Sampled object.
 
    [**Shots**](#Shots)
  Returns or sets the Sampled object.
 
    [**Time**](#Time)
  Retrieves/sets the sampled's time.

 ## Method Index
 
    [**Append**](#Append)
  Returns or sets the Sampled object.
 
    [**BindAnalysis**](#BindAnalysis)
  Add (bind) an analysis object to a Track.
 
    [**BreakInheritance**](#BreakInheritance)
  Returns or sets the Sampled object.
 
    [**GetKnownInterpolaters**](#GetKnownInterpolaters)
  Returns or sets the Sampled object.
 
    [**GetTotalDuration**](#GetTotalDuration)
  Returns the total duration
 
    [**RemoveAnalyses**](#RemoveAnalyses)
  Returns or sets the Sampled object.
 
    [**ReverseTime**](#ReverseTime)
  Returns or sets the Sampled object.
 
    [**SetObjectKeepingPosition**](#SetObjectKeepingPosition)
  Sets the object in the sampled.
 
    [**Split**](#Split)
  Returns or sets the Sampled object.

 ## Properties   

 ## Methods   

   **Parameters:**

     iObject
      The analysis to add (bind) to the Track
 
     iAnalysisMode
      Indicates the analysis status for iAnalysis
      CatSampledAnalysisOff
      CatSampledAnalysisOn,
      CatSampledAnalysisStop
      CatSampledAnalysisVerbose
 
     iMonitorMode
      Indicates the monitor status for iAnalysis - Off (0) or On (1)
