
# Adding Background Effects (Blur & Background Image)

This guide explains how to add video background effects to your React Native ApiRTC application.

---

## iOS — Background Blur via Portrait Effect

On iOS, background blur is provided by the system through the **Portrait Effect** (iOS 15+). No native code is required — the OS applies the blur directly on the camera feed before it reaches your app.

To enable it, add one of the following keys to your `Info.plist`:

**Option A — Enable Portrait Effect explicitly:**
```xml
<key>NSCameraPortraitEffectEnabled</key>
<true/>
```

**Option B — Enable VoIP mode** (also activates Portrait Effect, Studio Light, and Reactions):
```xml
<key>UIBackgroundModes</key>
<array>
    <string>voip</string>
</array>
```

Once either key is present, iOS will show the Portrait Effect toggle in the Control Center / camera UI. The user enables or disables it manually — your app does not need to control it programmatically.

> More information: [WWDC 2021 — Capturing depth in iPhone photography](https://developer.apple.com/videos/play/wwdc2021/10047/?time=1324)

---

## Android — Background Blur (Native ML Kit)

Background blur uses ML Kit Selfie Segmentation + RenderScript to separate the person from the background and apply a Gaussian blur. The blur is applied at the WebRTC VideoSource level, so **both the local preview and remote peers see the blurred video**.

### Architecture overview

```
Camera → VideoSource → [BlurVideoProcessor] → VideoTrack → RTCView + WebRTC encoder
                           ↑
                    ML Kit segmentation
                    RenderScript Gaussian blur
                    Canvas compositing
```

### Step 1 — Copy the native Kotlin files

Copy the following 3 files into your Android app's Java/Kotlin source directory (same directory as `MainApplication.java`):

| File | Source in this repo | Destination |
|---|---|---|
| `BackgroundBlurModule.kt` | `android/app/src/main/java/com/reactnativeapirtc/` | `android/app/src/main/java/<your/package>/` |
| `BlurVideoProcessor.kt` | `android/app/src/main/java/com/reactnativeapirtc/` | `android/app/src/main/java/<your/package>/` |
| `BackgroundBlurPackage.kt` | `android/app/src/main/java/com/reactnativeapirtc/` | `android/app/src/main/java/<your/package>/` |

If your app uses a different package name, update the first line of each file:
```kotlin
package com.reactnativeapirtc  // ← replace with your package name
```

### Step 2 — Copy the SVG icon components

```
assets/svg/Blur_on.js
assets/svg/Blur_off.js
```

### Step 3 — Update `android/app/build.gradle`

In the `defaultConfig` block, add RenderScript support:
```gradle
defaultConfig {
    // ... your existing config ...
    renderscriptTargetApi 21
    renderscriptSupportModeEnabled true
}
```

In the `dependencies` block, add the ML Kit dependency:
```gradle
dependencies {
    // ... your existing dependencies ...
    implementation("com.google.mlkit:segmentation-selfie:16.0.0-beta6")
}
```

### Step 4 — Register the package in `MainApplication.java`

In the `getPackages()` method of your `MainApplication.java`, add:
```java
@Override
protected List<ReactPackage> getPackages() {
    List<ReactPackage> packages = new PackageList(this).getPackages();
    packages.add(new AppLifecyclePackage());
    packages.add(new BackgroundBlurPackage()); // ← add this line
    return packages;
}
```

### Step 5 — JavaScript integration

Import the native module and icons:
```javascript
import { NativeModules, Platform } from 'react-native';
const { BackgroundBlurModule } = NativeModules;

import Blur_on from './assets/svg/Blur_on.js';
import Blur_off from './assets/svg/Blur_off.js';
```

Add `blur: false` to your component state:
```javascript
const initialState = {
  // ...
  blur: false,
};
```

Add the `toggleBlur` method:
```javascript
toggleBlur = async () => {
  if (Platform.OS !== 'android') return;
  if (!this.localStream) return;
  try {
    if (this.state.blur === false) {
      const videoTrack = this.localStream.data._tracks.find(t => t.kind === 'video');
      if (!videoTrack) return;
      await BackgroundBlurModule.enableBlur({
        streamReactTag: this.localStream.data._reactTag,
        trackId: videoTrack.id,
      });
      this.setState({ blur: true });
    } else {
      await BackgroundBlurModule.disableBlur();
      this.setState({ blur: false });
    }
  } catch (err) {
    console.error('Error toggling blur:', err);
  }
};
```

Disable blur when leaving the call:
```javascript
hangUp = () => {
  if (this.state.blur && Platform.OS === 'android') {
    try { BackgroundBlurModule.disableBlur(); } catch (e) {}
    this.setState({ blur: false });
  }
  // ... rest of hangUp logic
};
```

Add the blur button to your UI (Android only):
```jsx
{Platform.OS === 'android' && (
  <TouchableOpacity onPress={() => this.toggleBlur()}>
    {this.state.blur ? <Blur_on /> : <Blur_off />}
  </TouchableOpacity>
)}
```

### Notes & requirements

- **Minimum Android API:** 21 (Android 5.0) — required for RenderScript
- **Google Play Services:** The ML Kit selfie segmentation model is downloaded on first use. An internet connection is required the first time.
- **Performance:** Segmentation runs on every 5th frame (configurable via `SEGMENTATION_INTERVAL` in `BlurVideoProcessor.kt`). The blur applies to all frames using the cached mask.

---

## Android — Background Image Replacement

Background image replacement uses the same ML Kit Selfie Segmentation pipeline as blur, but composites a custom image behind the person instead of blurring the background.

### Architecture overview

```
Camera → VideoSource → [BackgroundImageProcessor] → VideoTrack → RTCView + WebRTC encoder
                              ↑
                    ML Kit segmentation (person mask)
                    Scale background Bitmap to frame size
                    Canvas compositing (image bg + sharp person)
```

### Step 1 — Copy the new native Kotlin file

`BackgroundBlurModule.kt`, `BlurVideoProcessor.kt` and `BackgroundBlurPackage.kt` must already be present (see blur section above).

Copy `BackgroundImageProcessor.kt` alongside them:

| File | Source | Destination |
|---|---|---|
| `BackgroundImageProcessor.kt` | `android/app/src/main/java/com/reactnativeapirtc/` | `android/app/src/main/java/<your/package>/` |

### Step 2 — Update `BackgroundBlurModule.kt`

Add the `imageProcessor` member and the `enableBackgroundImage` method (see updated file in this repo).

New JS bridge method:
```kotlin
@ReactMethod
fun enableBackgroundImage(config: ReadableMap, promise: Promise)
```
`config` expects `trackId` (video track id) and `imageUrl` (publicly accessible image URL).

Also update `disableBlur` to clear both processors, and `onCatalystInstanceDestroy` to clean up both.

### Step 3 — Copy the new SVG icon

```
assets/svg/Chevron_up.js
```

### Step 4 — JavaScript integration

#### Define the backgrounds list (module level)

```javascript
const BACKGROUNDS = [
  {id: 'none',  label: 'Aucun', type: 'none'},
  {id: 'blur',  label: 'Flou',  type: 'blur'},
  {id: 'beach', label: 'Plage', type: 'image',
   imageUrl: 'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1280',
   thumbUri: 'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=120&q=60'},
  // Add more: any public image URL works
];
```

#### Add to component state

```javascript
selectedBgEffect: 'none',   // 'none' | 'blur' | <image bg id>
videoEffectPanel: false,    // whether the panel is open
isApplyingBg: false,        // download/apply in progress
```

#### Add methods

```javascript
toggleVideoEffectPanel = () =>
  this.setState(prev => ({videoEffectPanel: !prev.videoEffectPanel}));

applyVideoEffect = async (bg) => {
  if (Platform.OS !== 'android' || !this.localStream) return;
  const videoTrack = this.localStream.data._tracks.find(t => t.kind === 'video');
  if (!videoTrack) return;
  this.setState({isApplyingBg: true});
  try {
    const base = {streamReactTag: this.localStream.data._reactTag, trackId: videoTrack.id};
    if      (bg.type === 'none')  await BackgroundBlurModule.disableBlur();
    else if (bg.type === 'blur')  await BackgroundBlurModule.enableBlur(base);
    else if (bg.type === 'image') await BackgroundBlurModule.enableBackgroundImage({...base, imageUrl: bg.imageUrl});
    this.setState({selectedBgEffect: bg.id});
  } catch (err) { console.error('Error applying video effect:', err); }
  finally { this.setState({isApplyingBg: false, videoEffectPanel: false}); }
};
```

#### Update hangUp

```javascript
hangUp = () => {
  if (this.state.selectedBgEffect !== 'none' && Platform.OS === 'android') {
    try { BackgroundBlurModule.disableBlur(); } catch (e) {}
    this.setState({selectedBgEffect: 'none', videoEffectPanel: false});
  }
  // ... rest of hangUp
};
```

#### UI — chevron split button + floating panel

```jsx
<View style={styles.ctrlGroup}>
  <TouchableOpacity style={styles.renderButtonComponent} onPress={() => this.muteVideo()}>
    {/* Camera_on / Camera_off icon */}
  </TouchableOpacity>
  {Platform.OS === 'android' && (
    <TouchableOpacity
      style={[styles.chevronBtn, this.state.videoEffectPanel && styles.chevronBtnOpen]}
      onPress={() => this.toggleVideoEffectPanel()}>
      <Chevron_up />
    </TouchableOpacity>
  )}
</View>

{this.state.videoEffectPanel && Platform.OS === 'android' && (
  <>
    <TouchableOpacity style={styles.panelOverlay} activeOpacity={1}
      onPress={() => this.setState({videoEffectPanel: false})} />
    <View style={styles.videoEffectPanel}>
      <Text style={styles.panelTitle}>Arrière-plan vidéo</Text>
      <View style={styles.bgOptionsGrid}>
        {BACKGROUNDS.map(bg => (
          <TouchableOpacity key={bg.id}
            style={[styles.bgOption, this.state.selectedBgEffect === bg.id && styles.bgOptionActive]}
            onPress={() => this.applyVideoEffect(bg)}
            disabled={this.state.isApplyingBg}>
            {/* None: ✕  |  Blur: <Blur_on />  |  Image: <Image source={{uri: bg.thumbUri}} /> */}
            <Text style={styles.bgOptionLabel}>{bg.label}</Text>
          </TouchableOpacity>
        ))}
      </View>
      {this.state.isApplyingBg && <Text style={styles.bgApplyingText}>Application…</Text>}
    </View>
  </>
)}
```

#### Required new styles (add to Styles.js)

| Style key | Purpose |
|---|---|
| `ctrlGroup` | `flexDirection: 'row'` wrapper for camera + chevron |
| `chevronBtn` | Narrow button (18px wide) next to camera |
| `chevronBtnOpen` | Blue tint when panel is open |
| `videoEffectPanel` | Absolute floating panel above button bar |
| `panelOverlay` | Full-screen transparent touchable to close panel |
| `bgOption` / `bgOptionActive` | Thumbnail buttons with active border |
| `bgOptionsGrid` | `flexDirection: 'row', flexWrap: 'wrap'` grid |
| `panelTitle` / `bgOptionLabel` / `bgApplyingText` | Text styles |

### Notes

- **Image download:** Downloaded once on selection on Android's native thread (no UI freeze). A loading indicator is shown during download.
- **Caching:** The downloaded Bitmap is scaled to camera frame size once and reused for all frames. Switching effects disposes the previous processor immediately.
- **Adding custom backgrounds:** Add entries to `BACKGROUNDS` with `type: 'image'` and any publicly reachable URL.
- **`disableBlur()` is universal:** It clears both blur and background image processors. Use it for the "None" option and in `hangUp`.
