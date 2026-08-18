# ABQTabularAmplitude (Object)

***   Represents a tabular amplitude (ABQTabularAmplitude) object.***

 **Role:** Access an Abaqus tabular amplitude or determine its properties.

 ## Property Index

    [**TimeAmplitudeTableSize**](#TimeAmplitudeTableSize)
  Returns the size of the time/amplitude table.

    [**TimeSpan**](#TimeSpan)
  Sets or returns the timespan in tabular amplitude.

 ## Method Index

    [**AddTimeAmplitudeTable**](#AddTimeAmplitudeTable)
  Adds a list of time and amplitude for the specified time span STEP_TIME or TOTAL_TIME
 The number of values in both of the parameters must
 match.

    [**GetTimeAmplitudeTable**](#GetTimeAmplitudeTable)
  Returns a list of time and amplitude for the specified timespan (STEP_TIME or TOTAL_TIME).

 ## Properties

 Returns the size of the time/amplitude table.

   **Returns:**
    The size of the time/amplitude table.

 Sets or returns the timespan in tabular amplitude.

   **Returns:**
    The timespan **
Legal values**:

  STEP_TIME
  TOTAL_TIME

 ## Methods

 Adds a list of time and amplitude for the specified time span STEP_TIME or TOTAL_TIME
 The number of values in both of the parameters must
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iTime
        The list of times.

     iAmplitude
                 The  list of amplitudes.

 Returns a list of time and amplitude for the specified timespan (STEP_TIME or TOTAL_TIME).

   **Parameters:**

     oTime
        The list of times.

     oTemperature
                 The list of amplitudes.
