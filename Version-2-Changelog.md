## v2.5.18
**Release Date: Jan 22, 2025 **
- Fixed insets issue for apps targeting api level 35 running on Android 15 devices
- Fixed back button issue when enableOnBackInvokedCallback flag is true in the AndroidManifest.xml file

## v2.5.9
**Release Date: Apr 12, 2023**
- Bug fixes for SurveyPresenter instantiation.

## v2.5.8
**Release Date: Apr 12, 2023**
- Bug fix for SurveyWall Orientation lock

## v2.5.7
**Release Date: Mar 8, 2023**
- Bug fixes for SurveyWall crashes

## v2.5.6
**Release Date: Feb 1, 2023**
- Fixed OnEventDismissed not firing from EventActivity

## v2.5.5
**Release Date: Jan 12, 2023**
- New Events Placement feature
- isEventAvailable method to check availability
- bug fix when passing null or non-null for customParameters and SurveyListener

## v2.2.0
- Networking improvements
- Response time optimization for in-app callback

## v2.0.15
- ANR Fix

## v2.0.14
- Clean up an empty network certificate warning 

## v2.0.13
- Added Remote error logging
- Google Play Services is now optional and will not be embededd but will use the on that is used in the app
- Performance enhancements 

## v2.0.12
- Fix: Failed to embed the support library

## v2.0.11
- Fix: remove obfuscation from custom paramerters objects

## v2.0.10
- Custom placement parameters
- Cleartext whitelist for SDK level 28 and above
- Handling native webview crashes
- Remove the webview zoom widget

## v2.0.9
- Fixes to support more surveys
- Undo the unsecure urls fix 

## v2.0.8
- Fix: Protect from unsecure survey urls

## v2.0.7
- Fix: Check rewards when SDK initialized
- Fix: Crash on 4.+ devices
- Support Local Storage

## v2.0.6
- Fix offer wall load crash
- In app rewards race condition 

## v2.0.5
- Support more survey providers
- Better exception reporting and handling
- Bug fixes

## v2.0.4
- Fix a typo in the SDK
- Supporting Pure Spectrum surveys

## v2.0.3
- Send a placement response when the SDK isn't ready
- Bug fixes

## v2.0.2
- Adding `hasHotSurvey` method to `TRPlacement`
- Fixing the `triggered_at` attribute
- Crash fixes

## v2.0.1
- Crash fix - The SDK may crash when pulling a new placement

## v2.0.0

**Version v2.0.0 isn't backwards compatible and will require code changes from previous versions**

- Introducing TRPlacement to evaluate availability and to display the survey wall
- Introducing TRReward to handle in app rewards
- Bug fixes