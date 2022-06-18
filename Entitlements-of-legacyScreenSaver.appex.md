To read the entitlements, use `codesign -d --entitlements :- "/System/Library/Frameworks/ScreenSaver.framework/PlugIns/legacyScreenSaver.appex"`

# macOS Ventura beta 1

Unchanged from Mojave 

```
com.apple.security.app-sandbox
com.apple.security.network.client
com.apple.security.network.server
com.apple.security.temporary-exception.yasb
com.apple.security.assets.pictures.read-only
com.apple.security.files.bookmarks.app-scope
com.apple.private.xpc.launchd.per-user-lookup
com.apple.security.cs.disable-library-validation
com.apple.security.files.user-selected.read-only
com.apple.security.temporary-exception.files.absolute-path.read-only
com.apple.security.temporary-exception.sbpl (allow mach-lookup mach-register)
com.apple.security.temporary-exception.mach-lookup.global-name
com.apple.CARenderServer
com.apple.CoreDisplay.master
com.apple.nsurlstorage-cache
com.apple.ViewBridgeAuxiliary
```

# macOS Mojave

```
com.apple.security.app-sandbox
com.apple.security.network.client
com.apple.security.network.server
com.apple.security.temporary-exception.yasb
com.apple.security.assets.pictures.read-only
com.apple.security.files.bookmarks.app-scope
com.apple.private.xpc.launchd.per-user-lookup
com.apple.security.cs.disable-library-validation
com.apple.security.files.user-selected.read-only
com.apple.security.temporary-exception.files.absolute-path.read-only /com.apple.security.temporary-exception.sbpl (allow mach-lookup mach-register)
com.apple.security.temporary-exception.mach-lookup.global-name
com.apple.CARenderServer
com.apple.CoreDisplay.master
com.apple.nsurlstorage-cache
com.apple.ViewBridgeAuxiliary
```



# macOS Big Sur 

```
com.apple.private.xpc.launchd.per-user-lookup
com.apple.security.app-sandbox
com.apple.security.cs.disable-library-validation
com.apple.security.files.user-selected.read-only
com.apple.security.network.client
com.apple.security.network.server
com.apple.security.temporary-exception.files.absolute-path.read-only
com.apple.security.temporary-exception.mach-lookup.global-name
com.apple.CARenderServer
com.apple.CoreDisplay.master
com.apple.nsurlstorage-cache
com.apple.ViewBridgeAuxiliary
com.apple.security.temporary-exception.sbpl
(allow mach-lookup mach-register)
com.apple.security.temporary-exception.yasb
```