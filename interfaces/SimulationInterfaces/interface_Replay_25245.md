# Replay (Object)

   The interface to access a CATIAReplay  
 
 Use this interface to customize the Replay object  

---

 ## Method Index
 
    [**AddProductMotion**](#AddProductMotion)
  Adds a product to be taken into account in the Replay object.
 
    [**AddSample**](#AddSample)
  Adds a sample(set of values) for a channel at a specific time

    [**GetNbProductMotion**](#GetNbProductMotion)
  Get the number of channel related to products.
 
    [**GetNbSample**](#GetNbSample)
  Get the number of samples for a channel number.
 
    [**GetProduct**](#GetProduct)
  Get the product for a channel.
 
    [**GetSamplePosition**](#GetSamplePosition)
  Get the sample values.
 
    [**GetSampleTime**](#GetSampleTime)
  Get the sample time.
 
    [**RemoveSample**](#RemoveSample)
  Remove a specific sample.

 ## Methods   

   **Parameters:**

     iProduct
   	CATIAProduct. Product to add.
 
     oChannel
   	Channel number.

   **Parameters:**

     iChannel
   	Channel number.
 
     iCurrentTime
   	Time.
 
     iPosition
   	Array of values to consider the the specified channel.

   **Parameters:**

     oNbChannel
   	Number of channel associated to products.

   **Parameters:**

     iChannel
   	Channel index.
 
     oNbSample
   	Number of samples.

   **Parameters:**

     iChannel
   	Channel index.
 
     oProduct
   	Product.

   **Parameters:**

     iChannel
   	Channel index.
 
     iSample
   	Sample index.
 
     oPosition
   	Array of values.

   **Parameters:**

     iChannel
   	Channel index.
 
     iSample
   	Sample index.
 
     oTime
   	Time value.

   **Parameters:**

     iChannel
   	Channel index.
 
     iSample
   	Sample index.

---
