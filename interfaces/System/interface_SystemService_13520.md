# SystemService (Object)

*** Represents an object which provides system services.***  

---

 ## Method Index
 
    [**Environ**](#Environ)
  Returns the value of an environment variable.
 
    [**Evaluate**](#Evaluate)
  Evaluates a scripted function.
 
    [**ExecuteBackgroundProcessus**](#ExecuteBackgroundProcessus)
  Executes an asynchronous process.
 
    [**ExecuteProcessus**](#ExecuteProcessus)
  Executes a synchronous process.
 
    [**ExecuteScript**](#ExecuteScript)
  Executes a scripted function.
 
    [**Print**](#Print)
  Prints a string on stdout.

 ## Methods   

   **Parameters:**

     iEnvString
      The name of the environment variable

 **Example:**
 
 This example retrieves the value of the PATH variable
 in the Value string.


   **Parameters:**

     iScriptText
    The program text
 
     iLanguage
    The language the program is written in
 
     iFunctionName
    The name of the function to invoke
 
     iParameters
    An array of parameters for the function
 
     oResult
    The value returned by the function (if any)

 **Example:**
 
 This example executes the function CATMain from the CodeToEvaluate string


   **Parameters:**

     iExecutablePath
      The path of the executable to run and its arguments
		If the executable is not present in the PATH environment variable, you must specify its
 	complete absolute path. If this path contains blanks, you must enclose it with the simple
		quote character ''' : 
		for example CATIA.SystemService.ExecuteBackgroundProcess "'C:\Program Files\myApp\myApp.exe' myArg".

   **Returns:** 
      Non significative return code. It's never the asynchronous process return code

 **Example:**
 
 This example executes the command located at 

 and doesn't wait the end of its execution.


   **Parameters:**

     iExecutablePath
      The path of the executable to run and its arguments.
       If the executable is not present in the PATH environment variable, you must specify its complete absolute path.
       If this executable path contains blanks, you must enclose it with the simple quote character ''' : 
            for example CATIA.SystemService.ExecuteProcessus "'C:\Program Files\myApp\myApp.exe' myArg".
       On Windows, to run a batch file you must execute the command interpreter :
            set the executable to cmd.exe 
            set the arguments to the following ones : /c plus the name of the batch file. 
            For example CATIA.SystemService.ExecuteProcessus "cmd.exe /c E:\MyBatchFile.bat"
       On Windows, an argument that contains a blank must be doubly enclosed ; first with the single quote character then,
            inside the single enclosing quote, with the double quote character.
            For example CATIA.SystemService.ExecuteProcessus "cmd.exe /c '" & Chr$(34) & "E:\My Bat File.bat" & Chr$(34) & "'" 

   **Returns:** 
      The synchronous process return code

 **Example:**
 
 This example executes the command located at 

 waits for it to end, and returns its return code.


   **Parameters:**

     iLibraryName
    The library in which the script is contained
 
     iLibraryType
    The type of the library
 
     iProgramName
    The name of the program in the library
 
     iFunctionName
    The name of the function to invoke
 
     iParameters
    An array of parameters for the function
 
     oResult
    The value returned by the function (if any)

 **Example:**
 
 This example executes the function CATMain in the program Macro1.catvbs contained by Part1.CATPart


   **Parameters:**

     iString
      The string to print

 **Example:**
 
 This example prints the string "Hello world!".


---
