# ManufacturingSetup (Object)

*** A ManufacturingSetup for a Manufacturing Document.***  

---

 ## Property Index
 
    [**Comment**](#Comment)
  Return the Default Comment of a Manufacturing Setup.
 
    [**Machine**](#Machine)
  Give the Machine linked to a Manufacturing Setup.
 
    [**MachiningAxisSystem**](#MachiningAxisSystem)
  Retrieves the Machining Axis system from a Manufacturing Setup.
 
    [**Product**](#Product)
  Associate the Product to a Manufacturing Setup.
 
    [**Programs**](#Programs)
  Give the List of Programs linked to a Manufacturing Setup.

 ## Method Index
 
    [**CreateMachine**](#CreateMachine)
  Initialise the Manufacturing Machine linked to a Manufacturing Setup.
 
    [**DesignGeometriesCount**](#DesignGeometriesCount)
  Returns the number of design geometries from a Manufacturing Setup.
 
    [**ExportCATSetting**](#ExportCATSetting)
  ExportCATSetting.
 
    [**FixtureGeometriesCount**](#FixtureGeometriesCount)
  Returns the number of fixture geometries from a Manufacturing Setup.
 
    [**GetMachiningAxisSystemName**](#GetMachiningAxisSystemName)
  Retrieves the Name of the Machining Axis system from a Manufacturing Setup.
 
    [**GetManufacturingView**](#GetManufacturingView)
  Retrieves the Manufacturing View from a  Manufacturing Setup.
 
    [**GetPartName**](#GetPartName)
  Retrieves the Name of the Design Part from a Manufacturing Setup.
 
    [**GetProductInstance**](#GetProductInstance)
  Give the Product of  the ProductList linked to a Manufacturing Setup.
 
    [**GetSafetyPlane**](#GetSafetyPlane)
  Retrieves the Safety Plane from a Manufacturing Setup.
 
    [**GetStockFromSetup**](#GetStockFromSetup)
  Retrieves the path of the Stock file from a Manufacturing Setup.
 
    [**GetToolChangePoint**](#GetToolChangePoint)
  Get the ToolChange point of the machine linked to a Manufacturing Setup.
 
    [**ImportCATSetting**](#ImportCATSetting)
  ImportCATSetting.
 
    [**InProcessModelBodiesCount**](#InProcessModelBodiesCount)
  Returns the number of In Process Model Bodies from a Manufacturing Setup.
 
    [**ListDesignGeometries**](#ListDesignGeometries)
  Retrieves the design geometries list from a Manufacturing Setup.
 
    [**ListDesignGeometriesProducts**](#ListDesignGeometriesProducts)
  Retrieves the design geometries products list from a Manufacturing Setup.
 
    [**ListFixtureGeometries**](#ListFixtureGeometries)
  Retrieves the fixture geometries list from a Manufacturing Setup.
 
    [**ListFixtureGeometriesProducts**](#ListFixtureGeometriesProducts)
  Retrieves the Fixture geometries products list from a Manufacturing Setup.
 
    [**ListInProcessModelBodies**](#ListInProcessModelBodies)
  Retrieves the In Process Model Bodies list from a Manufacturing Setup.
 
    [**ListStockGeometries**](#ListStockGeometries)
  Retrieves the stock geometries list from a Manufacturing Setup.
 
    [**ListStockGeometriesProducts**](#ListStockGeometriesProducts)
  Retrieves the Stock geometries products list from a Manufacturing Setup.
 
    [**ReadMfgData**](#ReadMfgData)
  ReadMfgData.
 
    [**SetDesignPart**](#SetDesignPart)
  Associates the design part to a Manufacturing Setup.
 
    [**SetProductAndReconciliate**](#SetProductAndReconciliate)
  Associate the Product to a Manufacturing Setup and reconciliate links.
 
    [**SetSafetyPlane**](#SetSafetyPlane)
  Associates a Safety Plane to a Manufacturing Setup.
 
    [**SetStock**](#SetStock)
  Associates a stock to a Manufacturing Setup.
 
    [**SetToolChangePoint**](#SetToolChangePoint)
  Initialise the ToolChange point of the machine linked to a Manufacturing Setup.
 
    [**SetToolChangePointByName**](#SetToolChangePointByName)
  Initialise the ToolChange point of the machine linked to a Manufacturing Setup.
 
    [**StockGeometriesCount**](#StockGeometriesCount)
  Returns the number of stock geometries from a Manufacturing Setup.

 ## Properties   

 **Example:**
 The following example return the comment SetupComment of to the manufacturing setup CurrentSetup


 **Example:**
 The following example returns the Machine linked to the manufacturing setup CurrentSetup


 **Example:**
 The following example retrieves the Machining Axis system oMachiningAxis from the manufacturing setup CurrentSetup


 **Example:**
 The following example associates the Product iProduct to the manufacturing setup CurrentSetup


 **Example:**
 The following example returns the list of Programs ProgramsList linked to the manufacturing Setup CurrentSetup


 ## Methods   

 **Example:**
 The following example initialise the machine Mfg3AxisWithTableRotationMachine as Manufacturing Machine in the manufacturing setup CurrentSetup


   **Parameters:**

     oDesignGeometriesListSize
      The number of design geometries of this setup

 **Example:**
 The following example retrieves the number of design geometries of 
 the setup CurrentSetup in DesignGeometriesListSize.


   **Parameters:**

     oFixtureGeometriesListSize
      The number of fixture geometries of this setup

 **Example:**
 The following example retrieves the number of fixture geometries of 
 the setup CurrentSetup in FixtureGeometriesListSize.


 **Example:**
 The following example retrieves the Name of the Machining Axis systemoMachiningAxisSystemName from the manufacturing setup CurrentSetup


 **Example:**
 The following example retrievec the Manufacturing View MfgView from the manufacturing setup CurrentSetup


 **Example:**
 The following example retrieves the Name of the Design PartoPartName from the manufacturing setup CurrentSetup


 **Example:**
 The following example returns the Product linked to the manufacturing setup CurrentSetup


 **Example:**
 The following example retrieves the Safety Plane oMathPLane from the manufacturing setup CurrentSetup
 The size of oMathPlane is 9 (origin, first direction, second direction) 


 **Example:**
 The following example retrieves the  the path of the Stock fileoStockPath from the manufacturing setup CurrentSetup


 **Example:**
 The following example gets the point with coordinates X,Y,Z as ToolChangePoint  in the manufacturing setup CurrentSetup


   **Parameters:**

     oIPMBodiesListSize
      The number of In Process Model Bodies of this setup

 **Example:**
 The following example retrieves the number of In Process Model Bodies  of 
 the setup CurrentSetup in IPMBodiesListSize.


   **Parameters:**

     oListOfDesignGeometries
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the design geometries list of 
 the manufacturing setup CurrentSetup in ListOfDesignGeometries.


   **Parameters:**

     oListOfDesignGeometriesProducts
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the design geometries list of 
 the manufacturing setup CurrentSetup in ListOfDesignGeometriesProducts.


   **Parameters:**

     oListOfFixtureGeometries
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the fixture geometries list of 
 the manufacturing setup CurrentSetup in ListOfFixtureGeometries.


   **Parameters:**

     oListOfFixtureGeometriesProducts
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the Fixture geometries list of 
 the manufacturing setup CurrentSetup in ListOfFixtureGeometriesProducts.


   **Parameters:**

     oListOfIPMBodies
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the In Process Model Bodies list of 
 the manufacturing setup CurrentSetup in ListOfIPMBodies.


   **Parameters:**

     oListOfStockGeometries
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the stock geometries list of 
 the manufacturing setup CurrentSetup in ListOfStockGeometries.


   **Parameters:**

     oListOfStockGeometriesProducts
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the Stock geometries list of 
 the manufacturing setup CurrentSetup in ListOfStockGeometriesProducts.


 **Example:**
 The following example associates the part iPart belonging to the Product iProduct to the manufacturing setup CurrentSetup


 **Example:**
 The following example associates the Product iProduct to the manufacturing setup CurrentSetup


 **Example:**
 The following example associates the Safety Plane iSafetyPlane belonging to the Product iProduct to the manufacturing setup CurrentSetup


 **Example:**
 The following example associates the stock iStock belonging to the Product iProduct to the manufacturing setup CurrentSetup


 **Example:**
 The following example initialise the point with coordinates X,Y,Z as ToolChangePoint  in the manufacturing setup CurrentSetup


 **Example:**
 The following example initialise the point PT23 as ToolChangePoint  in the manufacturing setup CurrentSetup


   **Parameters:**

     oStockGeometriesListSize
      The number of stock geometries of this setup

 **Example:**
 The following example retrieves the number of stock geometries of 
 the setup CurrentSetup in StockGeometriesListSize.


---
