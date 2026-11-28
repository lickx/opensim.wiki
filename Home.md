Welcome to the opensim wiki!

- Setting up [prim mail](Prim-mail)
- Setting up an [economy](Economy)
- Adult and PIOF [flags](User-Flags)
- New [configuration options](Configuration-Options)
- Changes in [scripting](Scripting)
- [Useful resources](Useful-resources)

For development on Windows [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) or [Visual Studio Code](https://code.visualstudio.com/download) is recommended.

For development on Linux [Jetbrains Rider](https://www.jetbrains.com/rider/) or [Visual Studio Code](https://code.visualstudio.com/download) is recommended. Traditional editors such as Vim or Emacs can also be used, but are harder to setup for autocompletion which is handy for big projects such as this.

In any case you need the [Dotnet 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).

Remember to run ```runprebuild``` before loading the project (OpenSim.sln).

# New features
- Send CHANGED_POSITION to rootprim only for faster performance (mantis 8539). For example for VRC trains.
- Full unicode support for profiles and profile picks
- Option to globally disable 'take copy' of objects marked as such
- Upgrade and fill in missing standard assets
- Implement prim e-mail by IMAP
- Both OpenSim and Robust now shutdown gracefully on SIGTERM
- Add save oar --tenant=<uuid> option to only include objects by user with uuid
- Preserve foreign creator info in IARs by default (can be overridden)
- Add Sqlite support for ARM64 linux
- Add mesh name assignment to prim if available in inner_instance_list (KanikaBreed, cherry-picked)
- Add extras and helpers for search, group notices etc.
- Load GroupsService via LocalServiceModule like other services. (amandaleeang, cherry-picked)

# Bug fixes
- Prefix object giver origin with ```http://slurl```, fixes 'decline' not working properly with RLVa (mantis 6311)
- Improve ```llMoveToTarget``` handling, especially useful for OpenCollar (mantis 8250)
- Implement ```local``` rotation parameter for LSL functions
- Fix viewers allowed/denied not working in simulators (OpenSim.ini)
- Disallow region owner to enter godmode by default (can be overridden)
- Make mousewalking as fast as with the keyboard arrows
- Safer land defaults, add info in parcel description such as the previous owner when abandoning
- Set attachments to group and resume scripts (if needed) when changing grouptag
- Enforcement of PIOF/18+ parcels and add the related LSL constants
- Update lastowner to owner on delete scene object to inventory
- Allow scripts to llHttpRequest primservers on private networks
- llGetTimeOfDay() and llGetRegionTimeOfDay based on Environment
- Correct offset clamp for PRIM_NORMAL (scripting)
- MySQL and PostgreSQL query optimizations
- Verify local creator names before adding to name cache
- Fix: send updated appearance back to self after outfit change (KanikaBreed, cherry-picked)
- Reinstate throwing error when dialog button length too long
- Fix last button character not printed
- Mantis 9242 - high unicode could not be stored in hovertext
- Use --default-user also for parcel owner not just parcel objects (load oar)
- Fix dead DenyIdentified/DenyTransacted estate-access enforcement chain (llaxton, cherry-picked)
- Fix parcel-for-sale classification to check ForSale flag instead of SalePrice > 0 (llaxton, cherry-picked)
- Honor per-item Export bit (llaxton, cherry-picked)
- bugfix dont assume dictionary order of post args (holoneon, cherry picked)
- Fix PresenceServerPostHandler login blocking for local loopback
- Start attachment scripts after late HG attach when agent is already root. (mantis 8366, amandaleeang, cherry-picked)
