# Change Log

All notable changes to Yandex Mobile Ads SDK will be documented in this file.

## Version 8.8.1

### Breaking Changes

* If you use CTV SDK 1.1.0 or 1.2.0, upgrade to the standalone CTV SDK before updating Mobile Ads. Mobile Ads no longer includes the CTV implementation required by those versions.

### Added

* Use `CtvAds` in the CTV SDK to configure consent, age restrictions, location tracking and ad audio independently of Mobile Ads.
* Added the androidx.browser:browser:1.8.0 dependency
* Added `<queries>` entries to the SDK manifest for Custom Tabs services and https browsers
* App parameters allowed for the original ad request are visible in Debug Panel history.

### Fixed

* Fixed access to CTV ad binding error details in release builds.
* Ad loading retries once after refreshing an SDK configuration rejected by the server.

## Version 8.8.0

### Added

* Offerwall ad format in the optional mobileads-offerwall library for Android API 23 and later.
* Debug Panel: test ads by mediation network, ad request history, and loading production ad units.

### Changed

* Allow R8 to further obfuscate and optimize internal SDK fields in minified applications.

### Fixed

* Improvements and optimizations

## Version 8.7.1

### Fixed
* Improvements and optimizations

## Version 8.7.0

### Breaking Changes

* SDK updates are distributed through the [Yandex Maven repository](https://ads.maven.yandex.net/). New SDK versions are no longer published to Maven Central. Add the repository with the required content filters to your Gradle configuration before upgrading; see the [setup instructions](https://ads.yandex.com/helpcenter/en/dev/android/quick-start).

### Added

* Added In-Stream L-shape playback on Android TV and support for seeking in custom In-Stream ad players.

### Fixed

* In-Stream ads played by the built-in SDK player release the video decoder on `InstreamAdBinder.unbind()` and continue from the same position with the same volume after `bind()`.
* Repeated BannerAdView.loadAd with a different ad unit ID now loads ads for that ad unit; an empty ad unit ID now triggers onAdFailedToLoad.
* The SDK reports App Open, interstitial and rewarded mediation ad show failures to the app and releases the ad.
* WebView of a native media asset is destroyed together with the ad and stops running JavaScript.
* Banner ad info, ad unit ID, additional text and creatives now describe the displayed ad while a refresh is loading or after it fails.

## Version 8.6.0

### Updated

* AppMetrica SDK to version 8.5.1

### Fixed

* `BannerAdView`: a redundant ad request is no longer sent when `loadAd` is called again with a different ad unit id. The ad unit id of a `BannerAdView` is fixed by its first load

## Version 8.5.0

### Fixed

* Compose `Banner`: the ad view is now owned by `BannerAdState` — create one state per ad slot
* Optimized In-Stream ad loading initialization
* Fixed a memory leak in Feed ads

## Version 8.4.0

### Added

* `YandexAds.adVolumeController` — API for controlling audio of ads rendered by the SDK
* Baseline Profile bundled in the AAR — faster SDK initialization and first ad load after install; no integration changes required

### Updated

* AppMetrica SDK to version 8.5.0
* The SDK manifest now declares package visibility for Google Play (`<queries>` with `com.android.vending`). It is merged into the host application manifest and does not change SDK behaviour on its own. Apps that do not need it can drop the entry with `<package android:name="com.android.vending" tools:node="remove" />`

### Fixed

* A crash (`NullPointerException`) while scrolling an ad gallery in apps with R8 enabled.
* A memory leak: the activity used to initialize the SDK could be retained for the lifetime of the process

## Version 8.3.0

### Updated

* Improved support for target SDK 36
* `density` added to `configChanges` of `AdActivity`. Apps declaring `AdActivity` in their own manifest should add it to prevent fullscreen ads from being dismissed on foldable devices

### Fixed

* Fullscreen ad dismissal on screen density change (foldable devices)

## Version 8.2.0

### Updated

* AppMetrica SDK to version 8.3.0

### Fixed

* Memory leak in AppOpenAd
* Native ad load cancellation hanging when load is canceled
* Mediation banner `onAdLoaded` callback not dispatched on the main thread
* Clicks behavior on Android 6
* Screen orientation lock on tablets
* Improvements and optimizations

## Version 8.1.0

### Updated

* AppMetrica SDK to version 8.1.0

### Fixed

* Memory leak in fullscreen ad formats
* Crash on certain devices
* Reading from main thread during SDK initialization
* Warning in Google Play Console

## Version 8.0.0
**[Full migration guideline](https://ads.yandex.com/helpcenter/ru/dev/android/release/8-0-0-migration)**

### Breaking Changes

* Removed `AdRequestConfiguration` and `NativeAdRequestConfiguration` → use `AdRequest`
* Removed `BannerAdView.setAdUnitId()` → pass `adUnitId` to `AdRequest.Builder("id")`
* Removed `setAge`, `setGender`, `setLocation`, `setContextQuery`, `setContextTags` from `AdRequest.Builder` → use `AdTargeting`
* Removed `setAdLoadListener` and similar setters → pass listener directly to `loadAd()`
* Removed `BannerAdSize.stickySize` and `BannerAdSize.inlineSize` → use `sticky` and `inline`
* Removed `info` and `adAttributes` → use `adInfo`; removed `AdInfo.data` and `AdInfo.adSize`
* Removed `NativeAd.creativeId` and `NativeAd.campaignId` → use `adInfo.creatives`
* Changed `warning` type in `NativeAdAssets`: `String?` → `NativeAdWarning?`
* `bindNativeAd` and `bindSliderAd` no longer throw exceptions → return `AdBindingResult`
* Removed native ad templates: `NativeBannerView`, `NativeTemplateAppearance`, `SizeConstraint`, and related classes
* Removed `ClosableBannerAdEventListener` and `ClosableNativeAdEventListener`
* Removed `onLeftApplication` and `onReturnToApplication` callbacks
* Removed `MobileAds` → use `YandexAds`; `setAgeRestrictedUser` → `setAgeRestricted`; `setLocationConsent` → `setLocationTracking`
* Removed `InstreamAdRequestConfiguration` → use `InstreamAdRequest`
* Moved `InstreamAdBinder` to `com.yandex.mobile.ads.instream.binder` package
* Renamed `InstreamAdBreak` → `AdBreakData`; replaced `Inroll` and `Pauseroll` → `InstreamAdBreak`
* Removed `InrollQueueProvider` and `PauserollQueueProvider` → use `instreamAd.instreamAdBreaks` with type filter
* Changed `onInstreamAdFailedToLoad(String)` → `onInstreamAdFailedToLoad(InstreamAdRequestError)`
* Removed `setInstreamAdLoadListener` → pass listener directly to `loadAd()`

### Added

* `AdTargeting` and `AdTargeting.Builder` for targeting parameters
* `suspend` overloads for all ad loaders (Kotlin Coroutines) with sealed `Success`/`Failure` results
* `AdInfo.creatives`, `AdInfo.extraData`, `AdInfo.partnerText`
* `Creative.placeId`, `Creative.offerId`
* `NativeAdWarning` with `value` and `minimumRequiredArea`
* `NativeAdMedia.hasVideo`
* `AdBindingResult`
* `InstreamAdBreakLoader` and `InstreamAdBreakLoadListener`
* `InstreamAdBreakRequest`
* `suspend` overloads for `InstreamAdLoader` and `InstreamAdBreakLoader`

### Updated

* `AdRequest.Builder` now accepts `adUnitId` as a constructor parameter
* `loadAd()` on all loaders now accepts listener as a parameter
* `NativeAdLoader.loadAd`, `SliderAdLoader.loadSlider`, `NativeBulkAdLoader.loadAds` — `NativeAdOptions` is now an optional parameter

#### Updated
* AppMetrica SDK version 8.0.0

## Version 7.18.8

### Fixed
* Improvements and optimizations

## Version 7.18.7

### Fixed
* Fixed memory leak in AppOpenAd format
* Fixed issues about insets usage

## Version 7.18.6

#### Updated
* AppMetrica SDK version updated to 7.14.3

#### Fixed
* Improvements and optimizations

## Version 7.18.5

#### Fixed
* Improvements and optimizations

## Version 7.18.4

#### Fixed
* Improvements and optimizations

## Version 7.18.3

#### Updated
* AppMetrica SDK version updated to 7.14.2

#### Fixed
* Improvements and optimizations

## Version 7.18.2

### Fixed
* Improvements and optimizations

## Version 7.18.1

### Fixed
* Improvements and optimizations

## Version 7.18.0

#### Updated
* AppMetrica SDK version updated to 7.14.0

### Fixed
* Improvements and optimizations

## Version 7.17.0

### Added
* Added `creativeId` and `campaignId` properties for ad
* Added new Bidder Token API methods
* Added default player for Instream API
* Added video dash format support
* Added html ad in Instream support

#### Updated
* DivKit version updated to 32.18.1
* AppMetrica SDK version updated to 7.13.0

### Fixed
* Improvements and optimizations

### Deprecated
* Deprecated old Bidder Token API methods

## Version 7.16.1

### Fixed
* Improvements and optimizations

## Version 7.16.0

### Added
* Improvements and optimizations
* Update AppMetrica SDK 7.12

## Version 7.15.2

### Added
* Added new InStream API (experimental)
* Improved ad validation

### Fixed
* Improvements and optimizations

## Version 7.15.1

#### Updated
* DivKit SDK version updated to 32.11.0

### Fixed
* Fixed compatibility with AGP 7
* Fixed insets processing for Unity integration
* Improvements and optimizations

## Version 7.15.0

### Added
* Added accessibility ids to Instream ad

#### Updated
* DivKit SDK version updated to 32.5.0
* AppMetrica SDK version updated to 7.10.0

### Fixed
* Fixed possible ANR during Native ad load

## Version 7.15.0-unity

#### Updated
* DivKit SDK version 30.23.0

### Fixed
* Fixed compatibility with AGP 7

## Version 7.14.1

### Fixed
* Improvements and optimizations

## Version 7.14.1-unity

#### Updated
* DivKit SDK version 30.23.0

### Fixed
* Fixed compatibility with AGP 7

## Version 7.14.0

### Fixed
* Fixed ANR when using Exoplayer
* Fixed other ANR and bugs

## Version 7.13.0

### Added
* Added QR Code for instream
* Improved image rendering
* Improved ad validation

#### Updated
* AppMetrica SDK version updated to 7.9.0

### Fixed
* Fixed ANR during heavy app initialization
* Fixed Out of Memory
* Fixed NPE when getting application context
* Fixed other ANR and bugs

## Version 7.12.3

### Fixed
* Improvements and optimizations

## Version 7.12.2

#### Updated

* DivKit SDK version 31.13.0

### Fixed

* Improvements and optimizations

## Version 7.12.1

#### Updated

* AppMetrica SDK version updated to 7.7.2

### Fixed

* Improvements and optimizations

## Version 7.12.0

#### Updated

* Prepare SDK for Android 16
* Migrate SDK and adapters to Gradle rich versions from Lint API

### Fixed

* Fix memory leak in video ads

## Version 7.11.0

#### Updated

* DivKit SDK version 31.4.0

### Fixed

* Improvements and optimizations

## Version 7.10.2

#### Updated

* DivKit SDK version 31.1.0

## Version 7.10.1

### Fixed

* Fixed a possible crash in the mediation banner during auto-refresh

## Version 7.10.0

### Updated

* DivKit version updated to 31.0.0
* AppMetrica SDK version updated to 7.6.0

### Fixed

* Improvements and optimizations

## Version 7.9.0

### Fixed

* Improvements and optimizations

## Version 7.8.1

### Fixed

* Fixed and improved the network stack operation

## Version 7.8.0

### Added

* Added API callback about closing banner ads
* Added API to get advertiser info in in-stream ads
* Added preview support for loading video

### Fixed

* Fixed ads appearance in edge-to-edge mode on API 35+
* Improved SDK ANR and crash collection
* Improvements and optimizations

## Version 7.7.0

### Added

* Added background image preloading
* Added preview support for loading image
* Added dependencies consistency verification through Gradle Rich Versions

### Fixed

* Fixed video controls displaying
* Improved SDK ANR and crash collection

#### Updated

* AppMetrica SDK version 7.3.0

## Version 7.6.0

### Fixed

* Fixed ANR when using media3 AdsLoader
* Improvements and optimizations

## Version 7.5.0

### Added

* Support for media3 in Instream Ads

### Updated

* DivKit version updated to 30.14.0
* AppMetrica version updated to 7.2.0

### Fixed

* Improvements and optimizations

## Version 7.4.0

### Fixed

* Fixed ANR during In-App Bidding ad requests
* Improvements and optimizations

## Version 7.3.0

### Updated

* DivKit version updated to 30.5.0

### Fixed

* Fixed the size of the banner while displaying mediation
* Improvements and optimizations

## Version 7.2.0

### Fixed

* Added keep rules for AGP resources shrinker
* Fixed memory leak in fullscreen ads
* Improvements and optimizations

## Version 7.1.0

#### Updated

* DivKit version updated to 30.2.0

### Fixed

* Implicit WebView initialization during ad load that could lead to ANR
* Improvements and optimizations

## Version 7.0.1

### Fixed

* Fixed compile-time build errors related to R8 and DebugPanel
* Improvements and optimizations

## Version 7.0.0

### Added

* Feed Ad format
* Debug Panel
* AdPod ads support
* Auto-preload support for fullscreen ads
* EndCard support for video ads
* Improvements and optimizations

### Fixed

* Fixed memory leaks and bugs

### Breaking changes

* Increased the minimum Android API level to 21
* Use BidderTokenLoader.loadBidderToken(Context, BidderTokenRequestConfiguration, BidderTokenLoadListener) instead of deleted BidderTokenLoader.loadBidderToken(Context, BidderTokenLoadListener)
* Use methods instead of property access syntax in Rating interface in Kotlin
* Override properties instead of methods in VideoPlayer in Kotlin
* Use property instead of method in MobileAds version obtaining in Kotlin
* See [migration guide](https://ads.yandex.com/helpcenter/en/dev/android/release/7-0-0-migration)

## Version 6.4.1

### Fixed

* Fixed a possible crash during initialization process

## Version 6.4.0

#### Added

* Improvements and optimizations

#### Updated

* Okio version updated to 3.4.0

## Version 6.3.0

#### Added

* Improvements and optimizations

## Version 6.2.0

#### Added

* Additional parameters for Open Bidding token generator

#### Updated

* AppMetrica SDK version updated to 6.0.0
* DivKit SDK version updated to 28.9.0

#### Fixed

* Fix callback for multi ads design

## Version 6.1.0

#### Added

* New video ads design
* Improved ads loading caching

#### Fixed

* Fixed Instream ads skin localization
* Instream ads navigation on Android TV

## Version 6.0.1

### Fixed

* Fixed handling of incompatible mediation adapters

## Version 6.0.0

### Added

* App Open Ad format
* New ad formats in rewarded
* Ability to close rewarded ad before reward
* Improvements and optimizations

### Breaking changes

* New banner ad size API
* Interstitial ad loading and ad show API decomposition
* Rewarded ad loading and ad show API decomposition
* See [migration guide](https://yandex.ru/support2/mobile-ads/ru/dev/android/release/6-0-0-migration)

## Version 5.10.0

#### Added

* Improvements and optimizations

## Version 5.9.0

#### Added

* Improvements and optimizations

#### Updated

* DivKit version updated to 25.2.0

## Version 5.8.0

#### Added

* Improved logs for SDK correct integration check
* Improvements and optimizations

#### Updated

* DivKit version updated to 24.3.0

## Version 5.7.0

#### Added

* Logs for SDK correct integration check
* Improvements and optimizations

## Version 5.6.0

#### Updated

* Kotlin Standard Library updated to 1.7.10

#### Fixed

* Fixed class VerifyError during dex2oat processing

## Version 5.5.1

#### Added

* Improvements and optimizations

## Version 5.5.0

#### Added

* Added explicit check for SDK API call just from the main thread
* Improvements and optimizations

#### Fixed

* Fixed possible crash during ad video playback

## Version 5.4.1

#### Fixed

* Fixed feedback drawing on miui

## Version 5.4.0

### Added

* Added support of COPPA

## Version 5.3.2

### Fixed

* Fixed ANR in SDK 5.3.1 during ad loading

## Version 5.3.1

### Added

* Improvements and optimizations

## Version 5.3.0

* Added SDK integration log
* Added getter for banner size
* Improvements and optimizations

## Version 5.2.0

### Breaking changes

* Feedback and domain native ads assets marked as required for all advertising creatives

### Added

* Improvements and optimizations

## Version 5.1.1

### Fixed

* Fixed possible crash with CMP libraries integration

## Version 5.1.0

### Fixed

* Fixed ANR issue

### Added

* Location consent flag
* Added playback events listener in In-Stream
* Improvements and optimizations

### Breaking changes

* Added playback events listener in In-Stream
* Added skip event in In-Stream ad player
* Added playback error reasons in In-Stream ad player

## Version 5.0.0

### Added

* Added performance improvements in In-Stream
* Added callback for ad buffering in In-Stream
* Improvements and optimizations

### Breaking changes

* Changed BlockID to AdUnitID in public API

## Version 5.0.0-beta.1

### Added

* Improvements and optimizations
* Added improvements for fullscreen designs

## Version 5.0.0-alpha.2

### Added

* Improvements and optimizations

#### Fixed

* Fixed bugs

## Version 5.0.0-alpha.1

### Added

* Added Kotlin dependency
* Added AdsLoader API for simplification of In-Stream integration
* Added automatic SDK initialization
* Added precaching for video ads
* Improved ads loading time
* Other improvements and optimizations

#### Fixed

* Fixed bugs

#### Updated

* Major API rework

#### Removed

* Removed deprecated and legacy API

## Version 4.5.0

### Added

* Added com.google.android.gms.permission.AD_ID permission declaration

## Version 4.4.1

### Added

* Added improvements for fullscreen designs
* Added support for initial ad player volume configuration based on video player volume in In-Stream
* Improvements and optimizations

### Updated

* Updated minimum supported AppMetrica SDK version to 4.0.0

## Version 4.4.0

### Added

* Added support for playing multiple video ads sequentially in In-Stream
* Added improvements for fullscreen designs
* Improvements and optimizations

## Version 4.3.0

### Added

* Improvements and optimizations

## Version 4.2.0

### Added

* Optimized rendering of rewarded ads
* Improvements and optimizations

#### Fixed

* Fixed bugs

## Version 4.1.1

#### Added

* Improvements and optimizations

## Version 4.1.0

#### Added

* Improvements and optimizations

## Version 4.0.0

#### Added

* Added new API for request ads
* Added support for a bulk ad request
* Added support for a social ad in In-Stream ads
* Added support for an outdated SDK version indicator
* Improved impression tracking
* Improved requests retry policy
* Updated minimum supported AppMetrica SDK version to 3.18.0
* Other improvements and optimizations

#### Fixed

* Fixed bugs

#### Removed

* Removed deprecated and legacy API

#### Updated

* Major API rework

## Version 3.3.0

#### Added

* Added support for Inrolls
* Added support for Pauserolls
* Improvements and optimizations

#### Fixed

* Fixed feedback displaying in NativeBannerView

## Version 3.2.0

#### Added

* Added method for Mobile Ads SDK initialization
* Added support for In-Stream ads
* Removed dependency from ExoPlayer
* Improvements and optimizations

#### Fixed

* Fixed crashes on wrapper ads loading in VAST
* Fixed cancel of video ads loading

## Version 3.1.1

#### Added

* Improved error indicator
* Improved ads tracking
* Improvements and optimizations

## Version 3.1.0

#### Added

* Added feedback asset to native ads templates
* Improvements and optimizations

#### Fixed

* Fixed displaying of controls during video play in native ads;
* Fixed displaying of the fullscreen ad cross in MIUI Dark Mode;
* Fixed measuring of MediaView size in the native ad template;

## Version 3.0.0

#### Added

* Added onImageAdLoaded callback to NativeAdLoader.OnLoadListener interface
* Added support for native video playback
* Added exoplayer dependency
* Improvements and optimizations

#### Removed

* Removed jar support
* Removed deprecated Vast API
* Removed deprecated constructor in class Tracker
* Removed ability to use ImageView in native ads. Please, use MediaView instead

## Version 2.180

#### Added

* Optimized presenting of fullscreen ads
* Improvements and optimizations

## Version 2.170

#### Added

* Improvements and optimizations

## Version 2.160

#### Added

* Improvements and optimizations

## Version 2.150

#### Added

* Improvements and optimizations

## Version 2.143

#### Added

* Improvements and optimizations

## Version 2.142

#### Added

* Improvements and optimizations

## Version 2.141

#### Added

* Improvements and optimizations

## Version 2.140

#### Added

* Added support for Native Ad Unit
* Improvements and optimizations

## Version 2.130

#### Added

* Added support for sticky banner
* Improvements and optimizations

## Version 2.120

#### Updated

* Improved the speed of loading and displaying native ads

#### Added

* Improvements and optimizations

## Version 2.113

#### Added

* Improvements and optimizations

## Version 2.112

#### Added

* Improvements and optimizations

#### Fixed

* Fixed displaying integration error indicator for native ads

## Version 2.111

#### Updated

* Optimized native ads memory usage

## Version 2.110

#### Added

* Added constructor NativeAdViewBinder$Builder(NativeAdView nativeAdView)

#### Fixed

* Fixed views reuse in native ads

#### Updated

* Improved native view visibility error indicator
* Improvements and optimizations

#### Deprecated

* Deprecated constructor NativeAdViewBinder$Builder(View nativeAdView) in favor of NativeAdViewBinder$Builder(
  NativeAdView nativeAdView)

## Version 2.101

#### Fixed

* Fixed lint error

#### Updated

* Improvements and optimizations

## Version 2.100

#### Added

* Added support for wrappers for VAST ads

#### Updated

* Improvements and optimizations

## Version 2.91

#### Added

* Added support for MediaView in native ad mediation

#### Updated

* Improvements and optimizations

## Version 2.90

#### Added

* Added support for VMAP format

#### Updated

* Improvements and optimizations

#### Deprecated

* Deprecated setOnLoadListener(OnLoadListener) method on NativeAdLoader in favor of setNativeAdLoadListener(
  OnImageAdLoadListener)

## Version 2.81

#### Updated

* Improvements and optimizations

## Version 2.80

#### Added

* Added support for rewarded ad
* Added MediaView and video support in native ad
* Added ability to specify age and gender in AdRequest
* Added VideoEventListener delegate to notify app when ad video completed
* Added support for GDPR to obtain and manage consent from users from GDPR region to serve personalized ads
* Added view visibility error indicator which should help to detect SDK integration problems while testing the
  application

#### Deprecated

* Deprecated setImageView method on NativeAppInstallAdView, NativeContentAdView and NativeImageAdView in favor of
  setMediaView

#### Updated

* Improvements and optimizations

## Version 2.75

#### Updated

* Improvements and optimizations

## Version 2.74

#### Updated

* Improvements and optimizations

## Version 2.73

#### Updated

* Improvements and optimizations

#### Fixed

* Fixed NPE in WebView

## Version 2.72

#### Updated

* Improvements and optimizations

## Version 2.71

#### Added

* Added native ad mediation.

#### Updated

* Improvements and optimizations

## Version 2.70

#### Added

* Automatic activation of the AppMetrica SDK.
* Feedback asset to Native Ads.

#### Updated

* Minor improvements and optimizations

## Version 2.62

#### Fixed

* Fixed VAST loading

#### Updated

* Minor improvements and optimizations

## Version 2.61

#### Added

* Added HTML banners and interstitials mediation

#### Fixed

* Fixed banner ad representation in IDE

#### Updated

* Minor improvements and optimizations

## Version 2.60

#### Updated

* Improved performance for loading ads

#### Fixed

* Fixed Memory Leak

## Version 2.51

#### Updated

* Improved performance for loading ads

## Version 2.50

#### Added

* Added native image ad type

## Version 2.41

#### Updated

* Minor improvements and optimizations

## Version 2.31-adapters

#### Updated

* Update AdMob and MoPub adapters

## Version 2.31

#### Updated

* Minor improvements and optimizations

## Version 2.30

#### Updated

* Minor improvements and optimizations

## Version 2.20

#### Added

* Added ability to get native ad asset values
* Added ability to load native ad images manually
* Added loaded image sizes configuration for native ads

## Version 2.13

#### Updated

* Minor improvements and optimizations

## Version 2.12

#### Updated

* Minor improvements and optimizations

## Version 2.11

#### Updated

* Minor improvements and optimizations

#### Fixed

* Fixed AdMob Adapters

## Version 2.10

#### Added

* Added native ads template view

## Version 2.02

#### Added

* Added native assets highlighting

#### Updated

* Updated minimum compatible AppMetrica version to 2.32
* Minor improvements and optimizations

## Version 2.01

#### Updated

* Minor improvements and optimizations

## Version 2.00

#### Added

* Added `InterstitialEventListener` interface

#### Updated

* Improved SDK behavior in low-memory environment
* Updated javadoc

## Version 2.00-beta-1

#### Added

* Added flexible banner sizes
* Added ability to control SDK logs
* Added ability to get SDK version

#### Updated

* Updated javadoc

#### Breaking changes

* Changed package directory path and name

## Version 1.92

#### Added

* Supported AdMob Adapters
* Supported all banner sizes
* Added custom parameters to AdRequest
* Added demo block ID to banner example

#### Fixed

* Fixed HTML escaped symbols in native ads texts
* Fixed errors

## Version 1.91-mopub

#### Added

* Supported MoPub Adapters

## Version 1.91

#### Added

* Added handling non-protocol links for images in native advertising
* Improved impression tracking

## Version 1.90

#### Added

* Added App Install native ad type
* Added ability to open web links in application or browser

#### Updated

* Updated AppMetrica to 2.00
* Raise minSdkVersion to 10 Android Level.
* Updated javadoc
