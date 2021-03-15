# App-ops
App-ops are used for two purposes: Access control and tracking

# app-op mode
```
MODE_DEFAULT : Default behavior, might differ from app-op to app-op

MODE_ALLOWED : Allow the access

MODE_FOREGROUND : Allow the access but only if the app is currently in the foreground

MODE_IGNORED : Don't allow the access, i.e. don't perform the requested action or return placeholder data

MODE_ERRORED : Throw a SecurityException on access. This can be suppressed by using a ...noThrow method to check the mode
```

# uid mode & package mode

App-ops can either be controlled for each uid or for each package ,
If the uid mode has been set, then the package mode will not be checked

```
            //uid mode
            UidState uidState = getUidStateLocked(uid, false);
            if (uidState != null && uidState.opModes != null
                    && uidState.opModes.indexOfKey(code) >= 0) {
                final int rawMode = uidState.opModes.get(code);
                return raw ? rawMode : uidState.evalMode(code, rawMode);
            }

            //package mode
            Op op = getOpLocked(code, uid, packageName, false, verify, false);
            if (op == null) {
                return AppOpsManager.opToDefaultMode(code);
            }
            return raw ? op.mode : op.evalMode();

```
[29 AppOpsService.java ](https://github.com/ikas-mc/platform_frameworks_base/blob/android10-release/services/core/java/com/android/server/appop/AppOpsService.java)

[AppOps](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/app/AppOps.md)