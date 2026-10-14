# Changes as compared to upstream OpenSim

Take care when using these features in attachments or stuff that is going to be rezzed and used in upstream or other forks, because in that case the script will fail to compile and run.

## Constants

- [PAYMENT_INFO_ON_FILE](https://wiki.secondlife.com/wiki/PAYMENT_INFO_ON_FILE) = 1
- [PAYMENT_INFO_USED](https://wiki.secondlife.com/wiki/PAYMENT_INFO_USED) = 2

Portability: Use the constant value, not the constant name if scripts are going to be run on upstream or other forks (ie. in attachments)

## Functions

### [llGetEnv](https://wiki.secondlife.com/wiki/LlGetEnv)
- "region_rating" -> Returns region maturity rating, without having to use the [dataserver](https://wiki.secondlife.com/wiki/LlRequestSimulatorData) (on par with SL)
- "grid" -> Returns grid name (on par with SL)
- "mailname" -> Returns hostname part for e-mail addresses of inworld objects on this region (new) - this can be set with `internal_object_host` under `[Email]` in OpenSim.ini

Portability: llGetEnv() returns an empty string if the simulator doesn't know the argument given to llGetEnv (ie. on upstream and other forks)

### [llApplyImpulse](https://wiki.secondlife.com/wiki/LlApplyImpulse), [llSetVelocity](https://wiki.secondlife.com/wiki/LlSetVelocity), [llSetAngularVelocity](https://wiki.secondlife.com/wiki/LlSetAngularVelocity)
- The local parameter is respected (on par with SL)  

Portability: A portable way to use local=TRUE on upstream and other forks, is multiplying the vector with llGetRot(), and leave local set to FALSE. For example: ```llApplyImpulse((myvector*llGetRot()), FALSE);```

### [llGetTimeOfDay](https://wiki.secondlife.com/wiki/LlGetTimeOfDay), [llGetRegionTimeOfDay](https://wiki.secondlife.com/wiki/LlGetRegionTimeOfDay)
- Now takes into account resp. parcel environment and region environment (on par with SL)
