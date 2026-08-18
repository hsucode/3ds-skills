# PspAttribute (Object)

*** Represents Attribute Interface to query Plant Ship objects' attributes.***  

 **Role**: To query and reset attributes.---

 ## Method Index
 
    [**GetMultiStringAttributeValues**](#GetMultiStringAttributeValues)
  Retrieves String values for the input attribute the type catPspIDLMultiString.
 
    [**GetParameter**](#GetParameter)
  Retrieve parameter for the input attribute name.
 
    [**GetType**](#GetType)
  Retrieves type of the input attribute.
 
    [**IsDerived**](#IsDerived)
  Retrieve Derived status for the input attribute.
 
    [**IsDiscrete**](#IsDiscrete)
  Query whether the input attribute is discrete or not.
 
    [**ListAttributes**](#ListAttributes)
  Retrieves a list of Attributes of an object in the the input domain ID.
 
    [**ListDoubleDiscreteValues**](#ListDoubleDiscreteValues)
  Retrieves double discrete values for the input attribute.
 
    [**ListEncodedDecodedDiscreteValues**](#ListEncodedDecodedDiscreteValues)
  Retrieves Encoded-decoded discrete values for the input attribute.
 
    [**ListIntegerDiscreteValues**](#ListIntegerDiscreteValues)
  Retrieve integer (long) discrete values for the input attribute.
 
    [**ListStringDiscreteValues**](#ListStringDiscreteValues)
  RetrievesString discrete values for the input attribute.
 
    [**ResetDerivedAttr**](#ResetDerivedAttr)
  Reset derived status of the attribute to not-derived.

 ## Methods   

   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
      List of string values

   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
      Parameter of the attribute      
 
   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
    Type of the attribute.  
 
   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
      TRUE if the attribute is derived  
 
   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name
 
     obStatus
     TRUE if attribute is discrete else FALSE

   **Returns:** 
     Discrete Type value 1-Standard 2-Encoded discrete

   Example:  


   **Parameters:**

     iDomainID
     Domain ID. If set to catPspIDLNone, then it will return attributes in 
  all the domains.

   **Returns:** 
     List of attributes
   ( A list of CATIAPspGroupables)

   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
      Discrete list of double values

   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name
 
     oLDiscreteEncodedValues
      Discrete list of encoded string values
 
     oLDiscreteDecodedValue
      Discrete list of decoded string values

   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
      Discrete list of integer values

   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   **Returns:** 
      Discrete list of string values

   Example:  


   **Parameters:**

     iAttributeName
     Attribute Name

   Example:  


---
