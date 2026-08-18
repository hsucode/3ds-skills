# RenderingLight (Object)

*** Represents a Rendering Light object.***  

---

 ## Property Index
 
    [**ActiveStatus**](#ActiveStatus)
  Returns or sets the light active status.
 
    [**Ambient**](#Ambient)
  Returns or sets the light ambient intensity of a light.
 
    [**Angle**](#Angle)
  Returns or sets the light angle of a spot light.
 
    [**AreaSamplesU**](#AreaSamplesU)
  Changes the number of samples taken in U direction of the area source.
 
    [**AreaSamplesV**](#AreaSamplesV)
  Changes the number of samples taken in V direction of the area source.
 
    [**AreaStatus**](#AreaStatus)
  Returns or sets the light area visibility status.
 
    [**AttenuationAngleRatio**](#AttenuationAngleRatio)
  Returns or sets the light attenuation angle ratio.
 
    [**AttenuationStartRatio**](#AttenuationStartRatio)
  Returns or sets the light attenuation start ratio.
 
    [**CausticPhotonsNumber**](#CausticPhotonsNumber)
  Changes the maximum number of caustic photons to emit from the light source.
 
    [**CylinderLightHeight**](#CylinderLightHeight)
  Returns or sets the cylinder light area radius.
 
    [**CylinderLightRadius**](#CylinderLightRadius)
  Returns or sets the cylinder light area radius.
 
    [**Diffuse**](#Diffuse)
  Returns or sets the light diffuse intensity of a light.
 
    [**DiskLightRadius**](#DiskLightRadius)
  Returns or sets the disk light area radius.
 
    [**EndDistance**](#EndDistance)
  Returns or sets the light maximum distance of illumination.
 
    [**EnergyFactor**](#EnergyFactor)
  Changes the factor for indirect illumination energy.
 
    [**FalloffExponent**](#FalloffExponent)
  Changes the light falloff exponent.
 
    [**GlobalPhotonsNumber**](#GlobalPhotonsNumber)
  Changes the maximum number of global illumination photons to emit from the light source.
 
    [**HardwareShadowSmoothing**](#HardwareShadowSmoothing)
  Returns or sets the light shadow smoothing.
 
    [**HardwareShadowStatus**](#HardwareShadowStatus)
  Returns or sets the light shadow status on environmemt.
 
    [**HardwareShadowTransparency**](#HardwareShadowTransparency)
  Returns or sets the light shadow transparency.
 
    [**IlluminationStatus**](#IlluminationStatus)
  Changes the indirect illumination status.
 
    [**Intensity**](#Intensity)
  Returns or sets the light intensity of a light.
 
    [**LightAreaType**](#LightAreaType)
  Returns or sets the light area type.
 
    [**Mode**](#Mode)
  Returns or sets the light mode.
 
    [**RectangleLightLength**](#RectangleLightLength)
  Returns or sets the light area length.
 
    [**RectangleLightWidth**](#RectangleLightWidth)
  Returns or sets the light area width.
 
    [**ShadowFittingMode**](#ShadowFittingMode)
  Returns or sets the light shadow fitting mode.
 
    [**ShadowMapSize**](#ShadowMapSize)
  Returns or sets the light shadow map size.
 
    [**ShadowObjectStatus**](#ShadowObjectStatus)
  Returns or sets the light shadow status on objet.
 
    [**ShadowStatus**](#ShadowStatus)
  Returns or sets the light shadow status.
 
    [**Specular**](#Specular)
  Returns or sets the light specular intensity of a light.
 
    [**SphereLightRadius**](#SphereLightRadius)
  Returns or sets the sphere light area radius.
 
    [**Type**](#Type)
  Returns or sets the light type.

 ## Method Index
 
    [**GetColor**](#GetColor)
  Returns the color of a light.
 
    [**GetOrigin**](#GetOrigin)
  Returns the coordinates of the origin of the light.
 
    [**GetShadowColor**](#GetShadowColor)
  Returns the color of a shadow.
 
    [**GetTarget**](#GetTarget)
  Returns the coordinates of the target point of the light.
 
    [**PutColor**](#PutColor)
  Sets the color of a light.
 
    [**PutOrigin**](#PutOrigin)
  Sets the coordinates of the origin of the light.
 
    [**PutShadowColor**](#PutShadowColor)
  Sets the color of a shadow.
 
    [**PutTarget**](#PutTarget)
  Sets the coordinates of the target point of the light.

 ## Properties   

 ## Methods   

   **Parameters:**

     oColor
      The color as a safe array made up of three doubles: r, g, b

   The array must be previously initialized.

   **Parameters:**

     oColor
      The color as a safe array made up of three doubles: r, g, b

   The array must be previously initialized.

 **Example:**
 
 This example sets the origin of the MyLight light.
 to the point with coordinates (10, 25, 15).
