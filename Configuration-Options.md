# GridCommon.ini
Default values are shown
```
[HGInventoryAccessModule]
; With OutboundPermission ```false```, this means your creations by default
; are non exportable (ie. can't transfer to other grids) unless you toggle
; them exportable in your creations' perms! If you want old non-secure
; behaviour like upstream OpenSim, set this to ```true```
OutboundPermission = false
```

# OpenSim.ini
Default values are shown
```
[Permissions]
    ; Disallow "take copy" of ANY object set as "Allow anyone to take a copy"
    ;take_copy_restricted = false
    
[YEngine]
    ; Used in inventory offer messages to show the giving object origin
    ; To make /decline work for RLVa inventory offers, this has to
    ; start with "http://slurl", however a webpage does not need to
    ; exist at given location. Your grid may choose to host a slurl.com-like
    ; webmap if desired, for example at http://slurl.yourgrid.com
    ; The dialog will display it inworld as: SlurlPrefix/regionname/x/y/z/
    ; In SL the prefix is: http://slurl.com/secondlife
    ;SlurlPrefix="http://slurl.opensim.local"

; If you run Robust gridservices yourself, you can instead fill in the AccessControl
; section in Robust.ini to make these settings gridwide rather than per-sim
[AccessControl]
    ;# {AllowedClients} {} {Bar (|) separated list of allowed clients} {}
    ;; Bar (|) separated list of viewers which may gain access to the regions.
    ;; One can use a substring of the viewer name to enable only certain
    ;; versions
    ;; Example: Agent uses the viewer "Imprudence 1.3.2.0"
    ;; - "Imprudence" has access
    ;; - "Imprudence 1.3" has access
    ;; - "Imprudence 1.3.1" has no access
    ; AllowedClients = ""

    ;# {DeniedClients} {} {Bar (|) separated list of denied clients} {}
    ;; Bar (|) separated list of viewers which may not gain access to the regions.
    ;; One can use a Substring of the viewer name to disable only certain
    ;; versions
    ;; Example: Agent uses the viewer "Imprudence 1.3.2.0"
    ;; - "Imprudence" has no access
    ;; - "Imprudence 1.3" has no access
    ;; - "Imprudence 1.3.1" has access
    ; DeniedClients = ""

    ; BuggedClients are problematic/bugged official viewers
    BuggedClients = "Firestorm-Release(x64)? +4.7.7.48706|Firestorm-Release(x64)? +6.6.8.68380|Firestorm-Release(x64)? +6.6.16.70339|Firestorm-Releasex64 +7.1.9.74745"
    ; CopybotClients are copybots impersonating (usually very old) legit viewers
    CopybotClients = "Firestorm-Release(x64)? +6.2.0|Firestorm-Release(x64)? +4.6.8.42696|Firestorm-Release(x64)? +6.3.2.58086|Firestorm-Release(x64)? +6.3.8.58105|Firestorm-Release(x64)? +6.4.13.63251|Firestorm-Release(x64)? +6.4.23.64823|Singularity Alpha( 64)? +1.8.7.7610"
    ; The + is needed for parsing by older OpenSim versions (<0.9.3.1),
    ; after the space before the version (it means 'one or more spaces')
    ; To deny these BuggedClients and CopybotClients, uncomment the next line:
    ;DeniedClients = "${AccessControl|BuggedClients}|${AccessControl|CopybotClients}"


; Note the [SMTP] section has been renamed to [Email]
[Email]
    ; Imap configuration for enableEmailToExternalObjects = true:

    ;# {IMAP_SERVER_TLS} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP use TLS?} {} false
    ; IMAP_SERVER_TLS = false

    ;# {IMAP_SERVER_HOSTNAME} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP server name?} {} 127.0.0.1
    ; IMAP_SERVER_HOSTNAME = 127.0.0.1

    ;# {IMAP_SERVER_PORT} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP server port?} {} 143
    ; If using IMAP with TLS, it is port 993
    ; IMAP_SERVER_PORT = 143

    ;# {IMAP_SERVER_LOGIN} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP server user name?} {}
    ; The user needs to have a Maildir folder in its homedirectory, with perms 700
    ; This can be made with: maildirmake.courier ~/Maildir
    ; IMAP_SERVER_LOGIN = foo

    ;# {IMAP_SERVER_PASSWORD} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP server password} {}
    ; IMAP_SERVER_PASSWORD = bar

    ; using TLS and an IMAP server with a self signed certificate you will need to set next two options false
    ;# {IMAP_VerifyCertChain} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP Verify cert chain option} {} true
    ; IMAP_VerifyCertChain = true
    ;# {IMAP_VerifyCertNames} {[Startup]emailmodule:DefaultEmailModule enabled:true} {IMAP Verify cert chain option} {} true
    ; IMAP_VerifyCertNames = true


```

# Robust.ini
Default values are shown
```
[GridInfoService]
; Needed for grid stats endpoint: http://example.com:8002/get_grid_stats
GridService = "OpenSim.Services.GridService.dll:GridService"

[Groups]
; Needed for the groupsservice
LocalServiceModule = "OpenSim.Addons.Groups.dll:GroupsService"

[HGFriendsService]
; To make profiles and messaging work for newly made HG friends that
; have never visited your grid before
GridUserService = "OpenSim.Services.UserAccountService.dll:GridUserService"
```

# Gloebit.ini (if you use our module)
These can also be defined in the [Economy] section of OpenSim.ini instead:
```
[Gloebit]
; Set to false if you don't want hypergrid visitors to buy non-free items:
;SellNonfreeToHGEnabled = true

; Set to false if you don't want hypergrid visitors to buy freebies:
;SellFreebieToHGEnabled = true
```