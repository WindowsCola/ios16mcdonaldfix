# ios16mcdonaldfix
Getting Mcdonald App working after the drop of the support in iOS 16.

This version of McDonald is based on the version 3.39.1, which is the last compatitable version of McDonald in iOS 16. By modifying the value and matching the lastest version of McDonald, it will completely restored the function of McDonald app.

Currently ,almost all of the features of McDonald app works in this patched version of McDonald. For example viewing the menu , locating the nearest restaurant, login in to the McDonald system, Ordering food and Complete the Payment, Using the featured Coupon , Playing Mini Games.

# Installation :

For iOS 16.0 - 16.6.1, 16.7 RC

Using trollstore to install it.
For futher steps on installation of trollstore, you may refer this link : https://ios.cfw.guide/installing-trollstore/

For iOS 16.7 - iOS 16.7.16

Using Sideloadly to sideload the ipa with computer. You will have to refresh the app every 7 days 

# How the "Update Required" screen is avoided

The force-update guard (`ServiceRepositoryImpl#requiresForceUpdate` inside
`Payload/GMALite.app/Frameworks/MultiplatformLibrary.framework`) compares the
**numeric build number (`CFBundleVersion`)** of the installed app against the
`minAppVersion` value delivered by Firebase Remote Config at runtime. It does
**not** compare the marketing version (`CFBundleShortVersionString`).

That is why editing only `CFBundleShortVersionString` is not enough, and why the
build number must stay above whatever minimum the server currently serves:

- `CFBundleShortVersionString` = `3.55.1` (current App Store version, used for
  display and for the "optional update" prompt against the App Store version).
- `CFBundleVersion` = `999999` (deliberately far above any real server minimum,
  so the local force-update check always passes).
- The same two values are also set in
  `Payload/GMALite.app/PlugIns/MDSCLiveTrackingExtension.appex/Info.plist` so the
  app and its extension stay consistent.

When Apple releases a newer version, update `CFBundleShortVersionString` in both
Info.plists; the build number can stay at `999999`.

