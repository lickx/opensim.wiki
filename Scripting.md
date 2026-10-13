# Changes as compared to upstream OpenSim

It is wise to not use these new features in scripts that are going to be run while abroad on the hypergrid, ie. in attachments. Other sims may run other versions of OpenSim that do not have these features, resulting in the script not being able to compile or run at all.

## Constants

Caution: For portability with upstream, use the actual value of the constant in your script, not its name.

- [PAYMENT_INFO_ON_FILE](https://wiki.secondlife.com/wiki/PAYMENT_INFO_ON_FILE) = 1
- [PAYMENT_INFO_USED](https://wiki.secondlife.com/wiki/PAYMENT_INFO_USED) = 2

## Functions

### [llGetEnv](https://wiki.secondlife.com/wiki/LlGetEnv)
- "region_rating" -> Returns region maturity rating, without having to use the [dataserver](https://wiki.secondlife.com/wiki/LlRequestSimulatorData) (on par with SL)
- "grid" -> Returns grid name (on par with SL)
- "mailname" -> Returns hostname part for e-mail addresses of inworld objects on this region (new) - this can be set with `internal_object_host` under `[Email]` in OpenSim.ini

### [llApplyImpulse](https://wiki.secondlife.com/wiki/LlApplyImpulse), [llSetVelocity](https://wiki.secondlife.com/wiki/LlSetVelocity), [llSetAngularVelocity](https://wiki.secondlife.com/wiki/LlSetAngularVelocity)
- The local parameter is respected (on par with SL)  

Caution: For portability with upstream, when wanting to use local=TRUE (which is only available in OpenSim/lickx), multiply the vector with llGetRot(), and set local to FALSE. For example: llApplyImpulse((myvector*llGetRot()), FALSE);

### [llGetTimeOfDay](https://wiki.secondlife.com/wiki/LlGetTimeOfDay), [llGetRegionTimeOfDay](https://wiki.secondlife.com/wiki/LlGetRegionTimeOfDay)
- Now takes into account resp. parcel environment and region environment (on par with SL)
