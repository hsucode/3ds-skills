# TritangentFillet (Object)

 The Tritangent Fillet feature : a fillet is built between 3 faces,  

 2 faces will be relimited, the third one ("face to remove") will  

 be used for fillet tangency ; this face will disappear within the resulting shape.  

---

 ## Property Index
 
    [**FaceToRemove**](#FaceToRemove)
  Returns the face to be removed by the tritangent fillet.
 
    [**FirstFace**](#FirstFace)
  Returns the first face limiting the tritangent fillet.
 
    [**SecondFace**](#SecondFace)
  Returns the second face limiting the tritangent fillet.

 ## Properties   

   **Returns:** 
    oFaceToRemove   The face to be removed by the fillet (@see CATIAReference for more information)
 
 **Example:**
 The following example returns in removedFace the face to be removed of  

 tritangent fillet firstTritangentFillet:


   **Returns:** 
    oFirstFace   The limiting face (@see CATIAReference for more information)
 
 **Example:**
 The following example returns in face1 the first limiting face of  

 tritangent fillet firstTritangentFillet:


   **Returns:** 
    oSecondFace   The limiting face (@see CATIAReference for more information)
 
 **Example:**
 The following example returns in face2 the second limiting face of  

 tritangent fillet firstTritangentFillet:


---
