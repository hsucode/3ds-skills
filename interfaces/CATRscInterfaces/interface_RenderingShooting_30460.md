# RenderingShooting (Object)

*** Represents a Material object.***  

---

 ## Property Index
 
    [**ActiveCamera**](#ActiveCamera)
  Returns or sets the active camera for shooting.
 
    [**ActiveEnvironment**](#ActiveEnvironment)
  Returns or sets the active environment for shooting.
 
    [**AmbientFactor**](#AmbientFactor)
  Returns or sets amount of ambient used for indirect illumination 
 (final gathering or global illumination).
 
    [**AntialiasingContrast**](#AntialiasingContrast)
  Returns or sets the antialiasing contrast threshold value.
 
    [**AntialiasingMaxSample**](#AntialiasingMaxSample)
  Returns or sets the antialiasing maximum sample number for image computation.
 
    [**AntialiasingMinSample**](#AntialiasingMinSample)
  Returns or sets the antialiasing minimum sample number for image computation.
 
    [**CartoonContourThickness**](#CartoonContourThickness)
  Returns or sets the cartoon contour thickness.
 
    [**CartoonShadingStatus**](#CartoonShadingStatus)
  Returns or sets the cartoon shading status of shooting.
 
    [**CartoonStatus**](#CartoonStatus)
  Returns or sets the cartoon status of shooting.
 
    [**CartoonStrokeStatus**](#CartoonStrokeStatus)
  Returns or sets the cartoon stroke status of shooting.
 
    [**CausticAccuracy**](#CausticAccuracy)
  Returns or sets the number of photons to use when estimating
 radiance for caustics.
 
    [**CausticRadius**](#CausticRadius)
  Returns or sets the maximum distance in which photons for
 caustics are located.
 
    [**CausticStatus**](#CausticStatus)
  Returns or sets the caustic status of shooting.
 
    [**DepthOfFieldRadius**](#DepthOfFieldRadius)
  Returns or sets the depth of field radius of confusion.
 
    [**DepthOfFieldStatus**](#DepthOfFieldStatus)
  Returns or sets the depth of field status of shooting.
 
    [**FinalGatheringAccuracy**](#FinalGatheringAccuracy)
  Returns or sets the number of rays shot in each final gather.
 
    [**FinalGatheringMaxRadius**](#FinalGatheringMaxRadius)
  Returns or sets the maximum distance in which a final gather
 result can be used.
 
    [**FinalGatheringMinRadius**](#FinalGatheringMinRadius)
  Returns or sets the minimum distance in which a final gather
 result can be used.
 
    [**FinalGatheringStatus**](#FinalGatheringStatus)
  Returns or sets the final gathering status of shooting.
 
    [**GlobalIlluminationAccuracy**](#GlobalIlluminationAccuracy)
  Returns or sets the number of photons to use when estimating
 radiance for global illumination.
 
    [**GlobalIlluminationRadius**](#GlobalIlluminationRadius)
  Returns or sets the maximum distance in which photons for
 global illumination are located.
 
    [**GlobalIlluminationStatus**](#GlobalIlluminationStatus)
  Returns or sets the global illumination status of shooting.
 
    [**GlowFlareDiffusion**](#GlowFlareDiffusion)
  Returns or sets the glow flare diffusion.
 
    [**GlowFlareFactor**](#GlowFlareFactor)
  Returns or sets the glow flare factor.
 
    [**GlowIntensity**](#GlowIntensity)
  Returns or sets the glow intensity factor.
 
    [**GlowRadialLineSize**](#GlowRadialLineSize)
  Returns or sets the glow radial lines size.
 
    [**GlowSize**](#GlowSize)
  Returns or sets the glow filter size in percentage of image size.
 
    [**GlowStarEffect**](#GlowStarEffect)
  Returns or sets the glow star effect.
 
    [**GlowStatus**](#GlowStatus)
  Returns or sets the glow status of shooting.
 
    [**GlowThreshold**](#GlowThreshold)
  Returns or sets the glow color threshold.
 
    [**ImageHeight**](#ImageHeight)
  Returns or sets the image height for shooting.
 
    [**ImageOutputDirectory**](#ImageOutputDirectory)
  Returns or sets the output directory for image.
 
    [**ImageOutputFormat**](#ImageOutputFormat)
  Returns or sets the file type used for saved image.
 
    [**ImageOutputName**](#ImageOutputName)
  Returns or sets the output name for image (extension excluded).
 
    [**ImageOutputType**](#ImageOutputType)
  Returns or sets the image output location.
 
    [**ImagePredefinedRatio**](#ImagePredefinedRatio)
  Returns or sets the image height for shooting.
 
    [**ImageWidth**](#ImageWidth)
  Returns or sets the image width for shooting.
 
    [**RaytracingStatus**](#RaytracingStatus)
  Returns or sets the the raytracing status for shooting.
 
    [**ReboundsCount**](#ReboundsCount)
  Returns or sets the maximum number of rebounds levels to 
 take into account for image computation.
 
    [**ReflectionsCount**](#ReflectionsCount)
  Returns or sets the maximum number of reflections levels to 
 take into account for image computation.
 
    [**RefractionsCount**](#RefractionsCount)
  Returns or sets the maximum number of refractions levels to 
 take into account for image computation.
 
    [**ShadowsStatus**](#ShadowsStatus)
  Returns or sets the shadows status of shooting.
 
    [**TexturesStatus**](#TexturesStatus)
  Returns or sets the textures status of shooting.

 ## Method Index
 
    [**AddActiveLight**](#AddActiveLight)
  Adds a new active light to the shooting active lights list.
 
    [**CountActiveLights**](#CountActiveLights)
  Returns the number of active light for the shooting.
 
    [**GetActiveLight**](#GetActiveLight)
  Returns the active light of the shooting using its index.
 
    [**RemoveActiveLight**](#RemoveActiveLight)
  Removes a light from the shootings active lights list.
 
    [**Render**](#Render)
  Render the shooting

 Caution: Product involved in rendering calculation should not be closed
 before the end of computation.

 ## Properties   

 ## Methods   
