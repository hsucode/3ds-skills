# ManufacturingOutputGenerator (Object)

*** Father object to generate output machining code.***  

---

 ## Method Index
 
    [**AddMeToBuffer**](#AddMeToBuffer)
  Management of specific buffer for aligned points elimination.
 
    [**GenerateOutputCode**](#GenerateOutputCode)
  Return the Output Code for an object in the right CNC Machine.
 
    [**GetAPTCode**](#GetAPTCode)
  Retrieve generated APT code.
 
    [**GetCurrentObject**](#GetCurrentObject)
  Get current object from buffer.
 
    [**HasToResetModalValues**](#HasToResetModalValues)
  Return the characteristic of an object : 
 Reset or not Modal Values.
 
    [**InitFileGenerator**](#InitFileGenerator)
  Init the Output Generator on the current Object and initialise all datas.
 
    [**IsModal**](#IsModal)
  Return the characteristic of an object : Modal or Not Modal.
 
    [**IsSimilarTo**](#IsSimilarTo)
  Implement a method to specify if two objects are same (when Modal Mode).
 
    [**RunFileGenerator**](#RunFileGenerator)
  Runs the Output Generator on the datas used for generation.
 
    [**SetCurrentObject**](#SetCurrentObject)
  Set current object to buffer.

 ## Methods   

   **Parameters:**

     iFormat
      Format of the output file : "APT", ...
 
     iFileName
      Output file name
 
     oData
      iData contains all the information about the generated NC code

   **Parameters:**

     iData
      iData contains all the information about the generated NC code
