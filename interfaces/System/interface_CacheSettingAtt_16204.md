# CacheSettingAtt (Object)

*** Represents the base object to handle the parameters of the cache.***  

---

 ## Property Index
 
    [**ActivationMode**](#ActivationMode)
  Returns or sets the activation state of cache.
 
    [**CacheMaxSizeMo**](#CacheMaxSizeMo)
  Returns or sets the value of the cache maximum size.
 
    [**LODMode**](#LODMode)
  Returns or sets the LOD generation mode parameter.
 
    [**LocalPath**](#LocalPath)
  Retrieves or sets the cache local path.
 
    [**ReleasedVoxel**](#ReleasedVoxel)
  Returns or sets the released voxel parameter.
 
    [**SizeControl**](#SizeControl)
   Return or sets the cache size control.
 
    [**TimestampMode**](#TimestampMode)
  Retrieves or sets the timestamp control.
 
    [**UTCTimeFormat**](#UTCTimeFormat)
  Retrieves or sets the the cache timestamp format.

 ## Method Index
 
    [**GetActivationModeInfo**](#GetActivationModeInfo)
   Retrieves informations about the Cache activation mode.
 
    [**GetCacheMaxSizeMoInfo**](#GetCacheMaxSizeMoInfo)
   Retrieves environment informations for the Cache maximum size.
 
    [**GetLODModeInfo**](#GetLODModeInfo)
   Retrieves environment informations for the LOD generation mode.
 
    [**GetLocalPathInfo**](#GetLocalPathInfo)
   Retrieves environment informations for the Cache local path.
 
    [**GetReleasePath**](#GetReleasePath)
  Retieves the cache release paths.
 
    [**GetReleasePathInfo**](#GetReleasePathInfo)
   Retrieves environment informations for the Cache release path.
 
    [**GetReleasedVoxelInfo**](#GetReleasedVoxelInfo)
   Retrieves environment informations for the Cache released voxel.
 
    [**GetSizeControlInfo**](#GetSizeControlInfo)
   Retrieves environment informations for the size control mode.
 
    [**GetTimestampModeInfo**](#GetTimestampModeInfo)
   Retrieves environment informations for the timestamp control mode.
 
    [**GetUTCTimeFormatInfo**](#GetUTCTimeFormatInfo)
   Retrieves environment informations for the timestamp control mode.
 
    [**PutReleasePath**](#PutReleasePath)
  Sets the cache release paths.
 
    [**SetActivationModeLock**](#SetActivationModeLock)
   Locks or unlocks the Cache Activation mode.
 
    [**SetCacheMaxSizeMoLock**](#SetCacheMaxSizeMoLock)
   Locks the paramater Cache maximum size.
 
    [**SetLODModeLock**](#SetLODModeLock)
   Locks or unlocks the LOD generation mode.
 
    [**SetLocalPathLock**](#SetLocalPathLock)
   Locks or unlocks the cache local path parameter.
 
    [**SetReleasePathLock**](#SetReleasePathLock)
   Locks or unlocks the cache local path parameter.
 
    [**SetReleasedVoxelLock**](#SetReleasedVoxelLock)
   Locks or unlocks the released voxel parameter.
 
    [**SetSizeControlLock**](#SetSizeControlLock)
   Locks or unlocks the cache size control parameter.
 
    [**SetTimestampModeLock**](#SetTimestampModeLock)
   Locks or unlocks the timestamp control in cache.
 
    [**SetUTCTimeFormatLock**](#SetUTCTimeFormatLock)
   Locks or unlocks the timestamp format.

 ## Properties   

 ## Methods   

   **Parameters:**

     ioRelPath
          a CATSafeArrayVariant of CATBSTR.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iRelPath
          a CATSafeArrayVariant of CATBSTR.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure
