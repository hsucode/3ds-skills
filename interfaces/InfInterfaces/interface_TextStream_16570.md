# TextStream (Object)

 The textstream object allows to manage input and output 
 for a text stream.  

---

 ## Property Index
 
    [**AtEndOfLine**](#AtEndOfLine)
  Returns a boolean value which specifies if the 
 index position in the stream is at a end of line.
 
    [**AtEndOfStream**](#AtEndOfStream)
  Returns a boolean value which specifies if the 
 index position in the stream is at a end of stream.

 ## Method Index
 
    [**Close**](#Close)
  Closes a text stream.
 
    [**Read**](#Read)
  Returns a string which contains a given number of characters
 from the current position in the stream.
 
    [**ReadLine**](#ReadLine)
  Returns a string which contains a line of charaters
 from the current position in the stream.
 
    [**Write**](#Write)
  Writes a string  in the text stream.

 ## Properties   

 **Example:**
 
 This example retrieves in EndLine the end of line value
 for  the TextStream TestStream.


 **Example:**
 
 This example retrieves in EndStream the end of stream value
 for  the TextStream TestStream.


 ## Methods   

 **Example:**
 
 This example closes the TextStream TestStream


   **Parameters:**

     iNumOfChar
      The number of characters to read.  

   **Returns:** 
    oReadString	 The retrieved string.  
 
 **Example:**
 
 This example retrieves the next fifty characters 
 of the TextStream TestStream in the 
 stream ReadString.


   **Returns:** 
    oReadLine	 The retrieved read line.  
 
 **Example:**
 
 This example retrieves the next line 
 of the TextStream TestStream in the 
 stream ReadString.


   **Parameters:**

     iWrittenString
      The string to write in the stream.  
 
 **Example:**
 
 This example write a string in the 
 the TextStream TestStream.


---
