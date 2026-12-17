## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.7.6">v3.7.6</a>
**Release Date: December 17, 2026**
- Stable Release 3.7.6
- Fixed wall navigation button cut-off on certain samsung devices (S24) 

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.7.5">v3.7.5</a>
**Release Date: December 16, 2026**
- Stable Release 3.7.5
- Expose 2 fields in TRSurvey
  - epc: publisher's share of earnings per click, in USD; 0 on the profiler tile (no score)  
  - conversionRate: whole-number percent; 100 when no rate is known (profiler tile and unscored campaigns)  
  - A refresh that changes only epc or conversionRate (same surveys) doesn't fire onSurveysRefreshed; reading the surveys again returns the updated values


## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.7.4">v3.7.4</a>
**Release Date: December 9, 2026**
- Stable Release 3.7.4
- Updated navigation bar logic
- Edge-to-edge wall
- Optimized consumer rules

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.8.1--beta03">v3.8.1--beta03</a>
**Release Date: October 22, 2026**
- Internal performance improvements and bug fixes.

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.7.3">v3.7.3</a>
**Release Date: October 21, 2026**
- Stable Release 3.7.3
- Internal performance improvements and bug fixes.

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.8.1--beta02/">v3.8.1--beta02</a>
**Release Date: October 21, 2026**
- No changes from previous 3.8.1--beta01

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.8.1--beta01/">v3.8.1--beta01</a>
**Release Date: September 22, 2026**
- Qualifications API added

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.8.0--rc2/">v3.8.0--rc2</a>
**Release Date: August 11, 2026**
- Google Play Console was flagging the SDK with a bitmap image optimization warning.  While not causing any SDK issues, the Google Play verbiage was still addressed:
  - If necessary, downscale interstitial notification images.
  - Replaced direct stream-to-bitmap decoding with download-to-file first then decode.

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.8.0--rc1/">v3.8.0--rc1</a>
**Release Date: July 20, 2026**
- 3.8.0 beta promoted to rc
- Added platform engine and version reporting attributes in order to provide better support.
- Fixed bug when publishers use the taskAffinity Android manifest attribute which causes the Wall to be launched as a separate process.

## <a href="https://repo1.maven.org/maven2/com/tapresearch/tapsdk/3.8.0--beta02/">v3.8.0--beta02</a>
**Release Date: May 1, 2026**
  - Survey wall activity 'edge-to-edge' for better overall experience and look.
  - Performance improvements

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.2">v3.7.2</a>
**Release Date: March 23, 2026**
- 3.7.2 promoted from 3.7.2--rc0

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.2--rc0">v3.7.2--rc0</a>
**Release Date: March 10, 2026**
- 3.7.2--rc0 promoted from 3.7.1--rc5 

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.1--rc5">v3.7.1--rc5</a>
**Release Date: February 27, 2026**
- Bug fixes and performance improvements

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.1--rc3">v3.7.1--rc4</a>
**Release Date: February 4, 2026**
- Added 'category' field to TRSurvey

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.1--rc3">v3.7.1--rc3</a>
**Release Date: February 2, 2026**
- Fixed ANR crash for local notifications
- Prevent posting of expired local notifications
- Fixed session over-reporting

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.1--rc2">v3.7.1--rc2</a>
**Release Date: Jan 27, 2026**
- Added Bonus Bar Progress information to Placement Details

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.1--rc1">v3.7.1--rc1</a>
**Release Date: Jan 7, 2026**
- Fixed initialization bug
- Internal optimizations

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.4">v3.6.4</a>
**Release Date: Jan. 7, 2026**
- Fixed initialization bug

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.1--rc0">v3.7.1--rc0</a>
**Release Date: Nov. 18, 2025**
- Added Grant Boost api
- Added Local notifications support
- Internal performance improvements
- Cold-start performance improvements

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.3">v3.6.3</a>
**Release Date: Oct. 15, 2025**
- Added getPlacementDetails api

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.2">v3.6.2</a>
**Release Date: Oct. 14, 2025**
- Improve cold-start performance

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.1">v3.6.1</a>
**Release Date: September 2, 2025**
* Fixed ANR crash reported by publisher

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.7.0--rc0">v3.7.0--rc0</a>
**Release Date: July 25, 2025**
* Internal improvements including code optimizations & obfuscation.

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.0">v3.6.0</a>
**Release Date: June 16, 2025**
* Android 16 compatibility re: orientation and foldable devices; hide rotate button when foldable device is fully open, show when foldable device is folded
* No longer surfacing initialization timeout errors
* Always surface sdk-ready regardless if any previous initialization errors have occurred
* More remote logging around canShowContentForPlacement and showContentForPlacement
* Foldable device fix for banners, interstitials, and quick questions

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.0--rc3">v3.6.0--rc3</a>
**Release Date: May 6, 2025**
- Android SDK Built with Kotlin 1.8.0 for better better cross-platform compatibility, particularly react-native versions <= 0.70.0 

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.0--rc2">v3.6.0--rc2</a>
**Release Date: May 2, 2025**
- Improved error tracking per showContentForPlacement & canShowContentForPlacement
- Internal performance improvements

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.0--rc1">v3.6.0--rc1</a>
**Release Date: Feb 6, 2025**
- Enhanced security per Google Play Store recommendations
- Enhanced error handling around placement ready events

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.6.0--rc0">v3.6.0--rc0</a>
**Release Date: Feb 4, 2025**
- Support currency sale feature for Wall Preview

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.5.3">v3.5.3</a>
**Release Date: Feb 6, 2025**
- Enhanced security per Google Play Store recommendations
- Enhanced error handling around placement ready events

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.5.2">v3.5.2</a>
**Release Date: Jan 16, 2025**
- Fixed edge-case crash in Survey Wall onDestroy
 
## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.5.1">~~v3.5.1~~</a>
**Release Date: Dec 19, 2024**
> [!CAUTION]
> Deprecated, please use v3.5.2+

- Fixed Survey Wall insets UI issue for apps that target Android api 35+ running on Android 15 devices
- Fixed back button issue when enableOnBackInvokedCallback = true in AndroidManifest.xml

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.5.0">v3.5.0</a>
**Release Date: Dec 16, 2024**
- Added TapResearch.setRewardCallback public api
- Added app set ID for better play store app tracking

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.4.1">v3.4.1</a>
**Release Date: Dec 16, 2024**
- Fixed edge-case crash on start-up

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.4.0">v3.4.0</a>
**Release Date: Oct 4, 2024**
• New feature: Wall Preview Offer Type
  - TapResearch.getSurveysForPlacement
  - TapResearch.showSurveyForPlacement
• Improved security

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.3.4">v3.3.4</a>
**Release Date: Aug 14, 2024**
- Added TapResearch.isReady() that indicates if the SDK is ready for use
- Fixed bug when trying to re-initialize the SDK after initially failing from being in airplane mode or no internet
- Stability improvements

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.3.3">v3.3.3</a>
**Release Date: Jul 18, 2024**
- Improved internal logging.

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.3.2">v3.3.2</a>
**Release Date: Jul 15, 2024**
- Changed min SDK from 24 to 23 to accommodate more publishers.

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.3.1">v3.3.1</a>
**Release Date: Jul 3, 2024**
- additional 'optionalParentActivity' added to showContentForPlacement as optional parameter (non-protocol breaking)

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.3.0">v3.3.0</a>
**Release Date: Jun 20, 2024**
- Handle rare error conditions gracefully, such as the unforeseen inability to create new WebView object
- More logging to be able to diagnose and troubleshoot mentioned conditions
- Add stack trace and memory snapshot to remote logger

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.2.9">v3.2.9</a>
**Release Date: Jun 4, 2024**
- Added ability to detect if the app is a react native integration and it’s plugin version
- Added ability to detect if underlying survey subsystem has encountered errors and recover and/or fail gracefully.
- Added ability to remotely toggle showContentForPlacement ‘retry’ if encounter internal error.
- Added a screen-on listener so the SDK can preemptively determine its state and recover, if necessary.
- Log SDK error events in order to better diagnose issues and make future improvements.

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.2.8--stable">v3.2.8--stable</a>
**Release Date: May 22, 2024**
- Added ability for surveys to be displayed on top of the device lock-screen

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.2.7">v3.2.7</a>
**Release Date: May 2, 2024**
- Improved sdk ready callback logic

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.2.6">v3.2.6</a>
**Release Date: May 1, 2024**
- Added screen rotate button for phones. Tablet & stability improvements

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.2.5">v3.2.5</a>
**Release Date: Apr 9, 2024**
- Stability updates, improved error handling

## <a href="https://artifactory.tools.tapresearch.io/artifactory/webapp/#/artifacts/browse/tree/General/tapresearch-android-sdk/com/tapresearch/tapsdk/3.2.4">v3.2.4</a>
**Release Date: Apr 5, 2024**
- Fraud-protection, stability updates, performance improvements

## v3.2.3
**Release Date: Feb 27, 2024**
- Bug fixes, logging improvements

## v3.2.2
**Release Date: Feb 7, 2024**
- Bug fixes, offer navigation improvements

## v3.2.1
**Release Date: Jan 25, 2024**
- Add quick question capability, stability updates

## v3.1.1-beta6
**Release Date: Jul 14, 2023**
- Bug Fixes

## v3.1.1-beta3
**Release Date: Dec 12, 2023**
- Bug Fixes

## v3.1.1-beta1
- Bug Fixes

## v3.1.0-beta8
- Move content callbacks out of SDK init

## v3.1.0-beta7
- Update minSdk to api 24
- Fix compatiblity with Android api below 33

## v3.1.0-beta6
- Custom params optimizaiton

## v3.1.0-beta5
- Update headers for device id

## v3.1.0-beta4
- Fix bug with reward and error callbacks

## v3.1.0-beta3
- Update callbacks

## v3.1.0-beta2
- Update custom params
- Enable error callbacks from backend

## v3.1.0-beta1
- Add feature to send dedicated user attributes
- Bug fix for content callbacks
- Add sdk ready callbacks

## v3.0.0-beta6
- Fix potential memory leaks.
- Add mechanisms for code quality improvements and refinement.

## v3.0.0-beta5
- Bug fixes for Java interoperability

## v3.0.0-beta4
- Updates and fixes for java interoperability. 
- SDK rewritten for stability, simplicity, and performance.
- Added ability for some realtime feature updates and bug fixes.
- Partial screen interstitials and banners.
- Removed the need to store placement objects.
- Improved error reporting.