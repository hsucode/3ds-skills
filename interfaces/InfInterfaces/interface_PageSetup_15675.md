# PageSetup (Object)

*** Represents the page setup.***  

 The page setup is the object that stores data which defines how your
 documents and images are actually printed on paper. 
 This data includes namely the paper size, the orientation,
 the bottom, top, right, and left margins, the zoom factor, the banner,
 and the printing quality.---

 ## Property Index
 
    [**Banner**](#Banner)
  Returns or sets the banner text.
 
    [**BannerPosition**](#BannerPosition)
  Returns or sets the banner position.
 
    [**BannerSize**](#BannerSize)
  Returns or sets Banner Size.
 
    [**Bottom**](#Bottom)
  Returns or sets the lower left corner location with respect to the bottom
 of the sheet of paper.
 
    [**BottomMargin**](#BottomMargin)
  Returns or sets the bottom margin.
 
    [**Color**](#Color)
  Returns or sets the color mode to use when printing.
 
    [**Dpi**](#Dpi)
  Returns or sets the printing dpi.
 
    [**Gamma**](#Gamma)
  Returns or sets Gamma factor for print.
 
    [**Left**](#Left)
  Returns or sets the lower left corner location with respect to the left
 of the sheet of paper.
 
    [**LeftMargin**](#LeftMargin)
  Returns or sets the left margin.
 
    [**LineCap**](#LineCap)
  Returns or sets Line cap for print.
 
    [**LineTypeOverlappingCheck**](#LineTypeOverlappingCheck)
  Returns or sets text Line type overlap check option for print.
 
    [**LineTypeSpecification**](#LineTypeSpecification)
  Returns or sets Line type specification for print.
 
    [**LineWidthSpecification**](#LineWidthSpecification)
  Returns or sets Line width specification for print.
 
    [**Logo**](#Logo)
  Returns or sets the file containing the logo image.
 
    [**LogoVisibility**](#LogoVisibility)
  Returns or sets LogoVisibility option for print.
 
    [**MaximumSize**](#MaximumSize)
  Returns or sets whether the document or the image should be printed
 at the maximum size with respect to the page size and margins.
 
    [**Orientation**](#Orientation)
  Returns or sets the paper orientation.
 
    [**PaperHeight**](#PaperHeight)
  Returns or sets the paper height.
 
    [**PaperSize**](#PaperSize)
  Returns or sets the paper size.
 
    [**PaperWidth**](#PaperWidth)
  Returns or sets the paper width.
 
    [**PrintRenderingMode**](#PrintRenderingMode)
  Returns or sets the printing rendering mode.
 
    [**Quality**](#Quality)
  Returns or sets the printing quality.
 
    [**RightMargin**](#RightMargin)
  Returns or sets the right margin.
 
    [**Rotation**](#Rotation)
  Returns or sets the rotation of the document or the image  to print.
 
    [**Scaling1To1**](#Scaling1To1)
  Returns or sets whether the document or the image should be printed
 with a zoom factor equals to 1 and the image to print
 lower left corner on the paper lower corner.
 
    [**TextBlanking**](#TextBlanking)
  Returns or sets the text blanking option in print
 Text will be printed in blanking rectangle
 Default value is FALSE

 **Example:**
 
 This example sets the text blanking option
 for the SetupForMyPrint page setup.
 
    [**TextScaling**](#TextScaling)
  Returns or sets text scaling option for print.
 
    [**TopMargin**](#TopMargin)
  Returns or sets the top margin.
 
    [**Use3DAccuracy**](#Use3DAccuracy)
  Returns or sets Use3DAccuracy option for print.
 
    [**UseImageSize**](#UseImageSize)
  Returns or sets the paper size to the image size.
 
    [**WhiteVectorsInBlack**](#WhiteVectorsInBlack)
  Returns or sets the white vectors in black option.
 
    [**Zoom**](#Zoom)
  Returns or sets the zoom factor to use when printing.

 ## Properties   

 **Example:**
 
 This example sets the banner text to the following:

     Printed by $USER at scale $SCALE on $MONTH/$DAY/$YEAR

 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the banner on the top side of the page
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets banner size
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the location of the lower left corner of the document
 or the image to print at 40 mm from the paper lower left corner
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the bottom margin for the SetupForMyPrint
 page setup to 10 mm.


 **Example:**
 
 This example sets the color mode to GreyScale
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the printing dpi
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets Gamma factor
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the location of the lower left corner of the document
 or the image to print at 25 mm from the paper lower left corner
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the left margin for the SetupForMyPrint
 page setup to 10 mm.


 **Example:**
 
 This example sets Line cap
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets Line type overlapping check option
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets Line type specification
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets Line width specification
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the logo file to the following file:
 e:\users\psr\Images\Logo.tif
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets LogoVisibility option
 for the SetupForMyPrint page setup.


 **True** if the document or the image is printed with the maximum
 size.
 This overrides the location properties, that is Left and Bottom,
 and the Zoom property values.

 **Example:**
 
 This example requests to print the document or the image with the
 SetupForMyPrint page setup at maximum size.


 **Example:**
 
 This example sets the paper orientation for the SetupForMyPrint
 page setup to catPaperLandscape.


 **Example:**
 
 This example sets the page height for the SetupForMyPrint
 page setup to 297 mm..


 **Example:**
 
 This example sets the page size for the SetupForMyPrint
 page setup to catPaperA4.


 **Example:**
 
 This example sets the page width for the SetupForMyPrint
 page setup to 210 mm..


 **Example:**
 
 This example sets the printing rendering mode
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the printing quality to draft
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the right margin for the SetupForMyPrint
 page setup to 12 mm.


 **Example:**
 
 This example sets the rotation to 90 degrees clockwise
 for the SetupForMyPrint page setup.


 **True** if the document or the image is printed with the zoom
 factor equals to 1 and the image to print
 lower left corner on the paper lower corner.
 This overrides the location properties, that is Left and Bottom,
 and the Zoom property values.

 **Example:**
 
 This example requests to print the document or the image with the
 SetupForMyPrint page setup.


 **Example:**
 
 This example sets the text blanking option
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets text scaling option
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the top margin for the SetupForMyPrint
 page setup to 15 mm.


 **Example:**
 
 This example sets Use3DAccuracy option
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the paper size to image size
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the Print White Vectors In Black option
 for the SetupForMyPrint page setup.


 **Example:**
 
 This example sets the zoom factor to 1.5
 for the SetupForMyPrint page setup.


---
