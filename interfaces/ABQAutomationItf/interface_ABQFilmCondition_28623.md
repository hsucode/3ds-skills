# ABQFilmCondition (Object)

***   Represents an Abaqus film condition (ABQFilmCondition) object.***

 **Role:** Access an Abaqus film condition object or determine its properties.

 ## Property Index

    [**ApplyUserSubroutine**](#ApplyUserSubroutine)
  Sets or returns the user subroutine flag.

    [**dependencies**](#dependencies)
  Returns the number of temperature-dependent film coefficients.

    [**filmCoeff**](#filmCoeff)
  Sets or returns the reference film coefficient if the film condition is not temperature dependent.

    [**sinkTemperature**](#sinkTemperature)
 Sets or returns the reference sink temperature.

    [**temperatureDependency**](#temperatureDependency)
  Sets or returns the temperature dependency.

 ## Method Index

    [**AddTempDependentFilmCoeffTable**](#AddTempDependentFilmCoeffTable)
  Adds a list of temperature dependent film coefficients if the film condition
 is temperature dependent.

    [**GetNameOfFilmCoeffAmplitude**](#GetNameOfFilmCoeffAmplitude)
  Returns the name of the amplitude that contains the variation of the the film coefficient with time.

    [**GetNameOfSinkAmplitude**](#GetNameOfSinkAmplitude)
  Returns the name of the amplitude that contains the variation of the sink temperature with time.

    [**GetTempDependentFilmCoeffTable**](#GetTempDependentFilmCoeffTable)
  Returns a list of temperature dependent film coefficients if the film condition
 is temperature dependent.

    [**SetNamedFilmCoeffAmplitude**](#SetNamedFilmCoeffAmplitude)
  Sets the name of the amplitude that gives the variation of the the film coefficient with time.

    [**SetNamedSinkAmplitude**](#SetNamedSinkAmplitude)
  Sets the name of the amplitude that contains the variation of the sink temperature with time.

 ## Properties

 Sets or returns the user subroutine flag.

   **Returns:**
     A boolean specifying whether a nonuniform film coefficient is defined in user subroutine FILM.

 Returns the number of temperature-dependent film coefficients.

   **Returns:**
    The number of temperature-dependent film coefficients.

 Sets or returns the reference film coefficient if the film condition is not temperature dependent.

   **Returns:**
    The reference film coefficient if the film condition is not temperature dependent.

Sets or returns the reference sink temperature.

   **Returns:**
    The reference sink temperature.

 Sets or returns the temperature dependency.

   **Returns:**
     A boolean specifying whether the film condition is dependent on temperature.

 ## Methods

 Adds a list of temperature dependent film coefficients if the film condition
 is temperature dependent. The number of values in both of the parameters should
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iFilmCoeff
        The list of film coefficients.

     iTemperature
                 The  list of temperatures.

 Returns the name of the amplitude that contains the variation of the the film coefficient with time.

   **Parameters:**

     ofilmAmplitude
       The name of the amplitude that contains the variation of the the film coefficient with time.

 Returns the name of the amplitude that contains the variation of the sink temperature with time.

   **Parameters:**

     osinkAmplitude
       The name of the amplitude that contains the variation of the sink temperature with time.

 Returns a list of temperature dependent film coefficients if the film condition
 is temperature dependent.

   **Parameters:**

     oFilmCoeff
        The list of film coefficients.

     oTemperature
                 The  list of temperatures.

 Sets the name of the amplitude that gives the variation of the the film coefficient with time.

   **Parameters:**

     ifilmAmplitude
       The name of the amplitude that gives the variation of the the film coefficient with time.

 Sets the name of the amplitude that contains the variation of the sink temperature with time.

   **Parameters:**

     isinkAmplitude
       The name of the amplitude that contains the variation of the sink temperature with time.
