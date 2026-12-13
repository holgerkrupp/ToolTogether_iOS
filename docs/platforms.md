# ToolTogether_iOS: Platform support

**Repository type:** Native app.

iPhone/iPad deployment settings are present in the Xcode project. This does not establish a web or Mac target.

## Build settings observed in source

These are values found in checked-in configurations, not a release matrix. They can differ by target/configuration. Use the actual build settings for the app, extension, package or test under change.

- [project.pbxproj](../ToolTogether.xcodeproj/project.pbxproj): `SDKROOT = iphoneos`, `TARGETED_DEVICE_FAMILY = "1,2"`, `IPHONEOS_DEPLOYMENT_TARGET = 26.4`.

## Source of truth

- [project.pbxproj](../ToolTogether.xcodeproj/project.pbxproj)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.
