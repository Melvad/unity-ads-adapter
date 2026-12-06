# Melvad Ads for Unity

Binary Unity adapter for Melvad's Android and iOS advertising SDKs. Version 1.0.5
supports rewarded video, fullscreen video, the fullscreen interstitial banner and banners
over the game, expandable ones included, through one C# API. Native Android SDK 1.0.8 and iOS SDK 1.0.8 are included.

## Install

Download a package from [Releases](https://github.com/Melvad/unity-ads-adapter/releases):

- `.tgz`: Unity → Window → Package Manager → + → Install package from tarball.
- `.unitypackage`: Unity → Assets → Import Package → Custom Package.

Use one installation method per project. The UPM package is also available through
`https://github.com/Melvad/unity-ads-adapter.git?path=Packages/com.melvad.ads#v1.0.5`.

Tested profile: Unity **6000.6.9f1**, IL2CPP ARM64, Android API 29+ and iOS 16+.
Install the build support module for your target platform; iOS builds require macOS
and Xcode. The package configures native dependencies automatically. Internet access
is needed for the native Android SDK's public Maven dependencies.

## Rewarded video

Resolve consent with your CMP before initialization. Use the client, inventory and
placement IDs assigned to your application. Run these calls on the Unity main thread:

```csharp
using Melvad.Ads;
using UnityEngine;

MelvadAds.Initialize(
    new MelvadConfiguration(clientId, Application.identifier),
    new PrivacyContext(gdprApplies, consentString, personalizationAllowed));

RewardedAd ad = MelvadAds.CreateRewardedAd();
ad.Loaded += () => Debug.Log("Rewarded ad ready");
ad.RewardEarned += () => Debug.Log("Native reward condition met");
ad.ShowFailed += error => Debug.LogWarning(error.Code);
ad.Closed += () => ad.Dispose();
ad.Load(new AdPlacement(inventoryId, placementId));
// In response to the player's Show action:
if (ad.CanShow) ad.Show();
```

`RewardEarned` requires an impression and full rewarded playback. `VideoCompleted`
alone does not grant a reward. Typical order: `Loaded → Shown → Impression →
VideoCompleted → RewardEarned → Closed`. Callbacks arrive on the Unity main thread.
Dispose stops callbacks; ordinary ads are disposed when their owning scene unloads.
The game manages its own pause, sound and orientation.

Optional `ad.Load(placement, new RewardVerification(opaquePlayerReference))` selects
server reward verification when configured for your account. The local callback does
not confirm a server balance; obtain that confirmation from your backend. Use an
opaque game reference rather than an email or advertising identifier.

## Fullscreen video and interstitial

`FullscreenVideoAd` and `InterstitialAd` share the load/show lifecycle of `RewardedAd`
without a reward. A fullscreen video reports `VideoCompleted`; the interstitial banner
closes through its own close control or, on Android, the system Back button.

```csharp
FullscreenVideoAd video = MelvadAds.CreateFullscreenVideoAd();
video.Closed += () => video.Dispose();
video.Load(new AdPlacement(inventoryId, videoPlacementId));

InterstitialAd interstitial = MelvadAds.CreateInterstitialAd();
interstitial.Closed += () => interstitial.Dispose();
interstitial.Load(new AdPlacement(inventoryId, interstitialPlacementId));
// At a natural pause in the game:
if (interstitial.CanShow) interstitial.Show();
```

Use placements configured for the matching format. Show fullscreen ads only at natural
breaks, not during gameplay input.

## Banners over the game

`BannerAd` is a banner drawn over the game: a fixed banner (320×50 or 300×250) at the
top or bottom of the safe area, or the adhesion banner docked to the bottom with its own
close button. `Load` prepares it hidden; `Show` and `Hide` toggle the same ad any number
of times without a new auction. `Impression` fires once, the first time the banner is
actually visible. A hidden banner does not take touches.

```csharp
BannerAd banner = MelvadAds.CreateBannerAd(BannerSize.Banner, BannerPosition.Bottom);
banner.Loaded += () => banner.Show();
banner.Load(new AdPlacement(inventoryId, bannerPlacementId));
// While a menu covers the bottom of the screen:
banner.Hide();
// Back to gameplay:
if (banner.CanShow) banner.Show();

BannerAd adhesion = MelvadAds.CreateAdhesionAd();
adhesion.Closed += () => adhesion.Dispose(); // the viewer closed it
adhesion.Load(new AdPlacement(inventoryId, adhesionPlacementId));
```

The placement must be configured for the same template: a fixed banner placement for
`CreateBannerAd`, an adhesion placement for `CreateAdhesionAd`. A response for the other
template fails with `LoadFailed`.

A placement may let its creative expand to the full window when the viewer taps it. For a
fixed banner say so when you create it: `CreateBannerAd(size, position, expandable: true)`;
the flag and the placement must agree. `Expanded` tells the game to stop taking input.
Leaving the expanded state follows the IAB MRAID standard: the close button, a creative
that closes itself and, on Android, the system Back button return the same banner to its
place and raise `Collapsed`. The ad is not removed. `Closed` comes only from the adhesion
banner's own close button, or from a creative that closes itself while not expanded or
unloads itself. `Hide` collapses an expanded banner first and clears `IsExpanded` at once. `Collapse`
returns an expanded banner to its place and keeps it shown; it does nothing otherwise.

On Android the expanded creative has its own window, and Unity pauses the game meanwhile,
as it does under any system window: game code does not run, and `Expanded` and `Collapsed`
arrive together once the viewer is back. So a game cannot call `Hide` or `Collapse` on an
expanded banner there; `Collapse` is for iOS, where the game keeps running.

Dispose banners with their scene, or pass
`keepAcrossScenes: true` and dispose them yourself.

## Documentation and license

- [Integration guide](https://melvad.com/developers?lang=en#unity-sdk)
- [License](LICENSE): Melvad SDK License; integration and distribution within your application are permitted under its terms.
- Third-party terms are preserved in `Licenses/` and the native SDK resources.

This repository distributes compiled DLL, AAR and XCFramework components. Native
headers and Swift module interfaces are supplied where needed for compilation.
