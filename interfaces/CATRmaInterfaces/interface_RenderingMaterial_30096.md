# RenderingMaterial (Object)

*** Represents an RenderingMaterial object.***  

 This object is used to manage the Rendering properties of a material.---

 ## Property Index
 
    [**AdaptiveCoeff**](#AdaptiveCoeff)
  Returns or sets the adaptive coeffcient of a material.
 
    [**AmbientCoefficient**](#AmbientCoefficient)
  Returns or sets the ambient coefficient of a material.
 
    [**Bump**](#Bump)
  Returns or sets the texture bump.
 
    [**ChessboardJointHeight**](#ChessboardJointHeight)
  Returns or sets the height of the join of a chessboard texture.
 
    [**ChessboardJointWidth**](#ChessboardJointWidth)
  Returns or sets the width of the join of a chessboard texture.
 
    [**ChessboardOffset**](#ChessboardOffset)
  Returns or sets the offset coefficient for a chessboard texture.
 
    [**ChessboardTileHeight**](#ChessboardTileHeight)
  Returns or sets the height of the tile of a chessboard texture.
 
    [**ChessboardTileWidth**](#ChessboardTileWidth)
  Returns or sets the width of the tile of a chessboard texture.
 
    [**ColorNumber**](#ColorNumber)
  Returns or sets the 3d texture color number.
 
    [**DiffuseCoefficient**](#DiffuseCoefficient)
  Returns or sets the diffuse coefficient of a material.
 
    [**EnvironmentImage**](#EnvironmentImage)
  Returns or sets the environment image pathname of a material.
 
    [**FlipU**](#FlipU)
  Returns or sets the texture flip status along U axis.
 
    [**FlipV**](#FlipV)
  Returns or sets the texture flip status along V axis.
 
    [**MappingType**](#MappingType)
  Returns or sets the mapping type of a material.
 
    [**Orientation**](#Orientation)
  Returns or sets the texture orientation.
 
    [**PositionU**](#PositionU)
  Returns or sets the texture position along U axis.
 
    [**PositionV**](#PositionV)
  Returns or sets the texture position along V axis.
 
    [**PreviewSize**](#PreviewSize)
  Returns or sets the preview size of a material.
 
    [**ReflectionHeight**](#ReflectionHeight)
  Returns or sets the non-linear reflection height of a material.
 
    [**ReflectionLength**](#ReflectionLength)
  Returns or sets the non-linear reflection length of a material.
 
    [**ReflectionMode**](#ReflectionMode)
  Returns or sets the non-linear reflection mode of a material.
 
    [**ReflectivityCoefficient**](#ReflectivityCoefficient)
  Returns or sets the reflectivity coefficient of a material.
 
    [**RefractionCoefficient**](#RefractionCoefficient)
  Returns or sets the refraction coefficient of a material.
 
    [**RepeatU**](#RepeatU)
  Returns or sets the texture repeat status along U axis.
 
    [**RepeatV**](#RepeatV)
  Returns or sets the texture repeat status along V axis.
 
    [**ScaleU**](#ScaleU)
  Returns or sets the texture scale along U axis.
 
    [**ScaleV**](#ScaleV)
  Returns or sets the texture scale along V axis.
 
    [**SpecularCoefficient**](#SpecularCoefficient)
  Returns or sets the specular coefficient of a material.
 
    [**SpecularExponent**](#SpecularExponent)
  Returns or sets the specular exponent of a material.
 
    [**TextureAmplitude**](#TextureAmplitude)
  Returns or sets the 3d texture amplitude coefficient.
 
    [**TextureComplexity**](#TextureComplexity)
  Returns or sets the 3d texture complexity.
 
    [**TextureGain**](#TextureGain)
  Returns or sets the 3d texture gain coefficient.
 
    [**TextureImage**](#TextureImage)
  Returns or sets the texture image pathname of a material.
 
    [**TexturePerturbation**](#TexturePerturbation)
  Returns or sets the 3d texture perturbation coefficient.
 
    [**TextureTurbulence**](#TextureTurbulence)
  Returns or sets the 3d texture turbulence status.
 
    [**TextureType**](#TextureType)
  Returns or sets the texture type of a material.
 
    [**TextureVeinAmplitude**](#TextureVeinAmplitude)
  Returns or sets the 3d texture vein amplitude coefficient.
 
    [**TransparencyCoefficient**](#TransparencyCoefficient)
  Returns or sets the transparency coefficient of a material.

 ## Method Index
 
    [**Get3DTextureColor**](#Get3DTextureColor)
  Returns one color of a 3d texture.
 
    [**Get3DTextureColorCoefficient**](#Get3DTextureColorCoefficient)
  Returns one color coefficient of a 3d texture.
 
    [**Get3DTextureOrientation**](#Get3DTextureOrientation)
  Returns the orientation of a texture.
 
    [**Get3DTexturePosition**](#Get3DTexturePosition)
  Returns the position of a texture.
 
    [**Get3DTextureScale**](#Get3DTextureScale)
  Returns the scale of a texture.
 
    [**GetAmbientColor**](#GetAmbientColor)
  Returns the ambient color of a material.
 
    [**GetDiffuseColor**](#GetDiffuseColor)
  Returns the diffuse color of a material.
 
    [**GetSpecularColor**](#GetSpecularColor)
  Returns the specular color of a material.
 
    [**GetTransparencyColor**](#GetTransparencyColor)
  Returns the transparent color of a material.
 
    [**Put3DTextureColor**](#Put3DTextureColor)
  Sets one color of a 3d texture.
 
    [**Put3DTextureColorCoefficient**](#Put3DTextureColorCoefficient)
  Sets one color coefficient of a 3d texture.
 
    [**Put3DTextureOrientation**](#Put3DTextureOrientation)
  Sets the orientation of a texture.
 
    [**Put3DTexturePosition**](#Put3DTexturePosition)
  Sets the position of a texture.
 
    [**Put3DTextureScale**](#Put3DTextureScale)
  Sets the scale of a texture.
 
    [**PutAmbientColor**](#PutAmbientColor)
  Sets the ambient color of a material.
 
    [**PutDiffuseColor**](#PutDiffuseColor)
  Sets the diffuse color of a material.
 
    [**PutSpecularColor**](#PutSpecularColor)
  Sets the specular color of a material.
 
    [**PutTransparencyColor**](#PutTransparencyColor)
  Sets the transparent color of a material.

 ## Properties   

 ## Methods   

   **Parameters:**

     iColorIndex
      The index of the color to access

   **Returns:** 
    the color as a safe array made up of three doubles: r, g, b   

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.
 N.B. Parameter useless for image textures.

   **Parameters:**

     iColorIndex
      The index of the color to access.

   **Returns:** 
    the color coefficient.   

   If the color is enable, the color coefficient value should range from 0 to 1.

   If color is disable, the color coefficient is equal to -1.

 N.B. Parameter useless for rock, chessboard and image textures.

   **Returns:** 
    the orientation as a safe array made up of three doubles: rotationX, rotationY, rotationZ.   

   The array must be previously initialized.

   **Returns:** 
    the position as a safe array made up of three doubles: positionX, positionY, positionZ.   

   The array must be previously initialized.

   **Returns:** 
    the scale as a safe array made up of three doubles: scaleX, scaleY, scaleZ.   

   The array must be previously initialized.

   **Returns:** 
    the color as a safe array made up of three doubles: r, g, b   

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Returns:** 
    the color as a safe array made up of three doubles: r, g, b   

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Returns:** 
    the color as a safe array made up of three doubles: r, g, b   

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Parameters:**

     oTransparencyColor
      The color as a safe array made up of three doubles: r, g, b

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Parameters:**

     iColorIndex
      The index of the color to access.

     i3DTextureColor
      The color as a safe array made up of three doubles: r, g, b

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.
 N.B. Parameter useless for image textures.

   **Parameters:**

     iColorIndex
      The index of the color to access.

     i3DTextureColorCoefficient.
      The color coefficient.

   If color is enable, the color coefficient value should range from 0 to 1.

   If color is disable, the color coefficient should be equal to -1.

 N.B. Parameter useless for rock, chessboard and image textures.

   **Parameters:**

     i3DTextureOrientation
      The orientation as a safe array made up of three doubles: rotationX, rotationY, rotationZ.

   The array must be previously initialized.

   **Parameters:**

     i3DTexturePosition
      The position as a safe array made up of three doubles: positionX, positionY, positionZ.

   The array must be previously initialized.

   **Parameters:**

     i3DTextureScale
      The scale as a safe array made up of three doubles: scaleX, scaleY, scaleZ.

   The array must be previously initialized.

   **Parameters:**

     oAmbientColor
      The color as a safe array made up of three doubles: r, g, b

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Parameters:**

     oDiffuseColor
      The color as a safe array made up of three doubles: r, g, b

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Parameters:**

     oSpecularColor
      The color as a safe array made up of three doubles: r, g, b

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

   **Parameters:**

     iTransparencyColor
      The color as a safe array made up of three doubles: r, g, b

   The r, g, b values ranges from 0 to 255.

   The array must be previously initialized.

---
