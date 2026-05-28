# Nitro MaskedView — POC Handoff

> **How to use this doc:** Paste this whole file into a new Claude Code session that's
> running inside (or alongside) your app + the freshly scaffolded Nitro package. It
> contains all the context, the decision, the 4 source files you write by hand, the
> runbook, and the original library's logic as reference. Everything needed to build
> and validate the POC is here.

---

## 0. One-paragraph context

We're building an **in-house** React Native MaskedView as a **Nitro View** (Swift + Kotlin),
**New Architecture only, RN ≥ 0.78**. This replaces depending on
`@react-native-masked-view/masked-view` (a legacy-arch Obj-C++/Java library). MaskedView is
trivial: **one prop** (`androidRenderingMode`), **no methods**, and its whole job is to treat
its **first child as a mask** over the remaining children. Perf is dominated by GPU
compositing, not prop bridging — so Nitro is chosen for **Swift/Kotlin DX**, not speed.

## 1. The single risk this POC must settle

> **Does Fabric mount the JSX children into the native view that Nitro hands you, in order?**

Nitro Views are documented around *props → one native view*; child-mount lifecycle hooks are
**not** documented. The plan relies on **platform-native child callbacks** instead
(`didAddSubview` on iOS, `onViewAdded`/`getChildAt(0)` on Android), which fire regardless of who
adds the subview. **Validation = the mask visibly clips the content on both platforms.**

**Fallback if children don't arrive in the native view:** change the API to pass the mask as a
**dedicated prop / nested Nitro view** instead of child[0]. This is acceptable because the API
is ours (in-house).

## 2. How the original library works (reference)

**iOS** (`ios/RNCMaskedView.m`): first react-subview → `self.maskView`; rest → `addSubview:`.
UIKit does alpha masking on the GPU. (The border-rendering `displayLayer:` stub is only needed
because the original subclassed `RCTView`; our plain `UIView` doesn't need it.)

**Android** (`android/.../RNCMaskedView.java`): child 0 is kept in the tree but set
`INVISIBLE`, snapshotted to a `Bitmap`, and composited with `PorterDuff.Mode.DST_IN` in
`dispatchDraw`. `androidRenderingMode` toggles `LAYER_TYPE_SOFTWARE`/`HARDWARE` (software enables
animated masks). **This logic is pure Android `Canvas` code — it ports 1:1 to Kotlin and is
low-risk.**

**Fabric fallback path** (if you ever abandon Nitro): the official codegen migration already
exists in git history at commit `b5dc9d0` ("feat(#162): fabric support"), later reverted in
`a6e0d3d`. It uses `RCTViewComponentView` + `mountChildComponentView`/`unmountChildComponentView`
(index 0 = mask) on iOS. Good reference for the index-based child handling.

## 3. Bootstrap the package

```sh
npx nitrogen@latest init react-native-nitro-masked-view
cd react-native-nitro-masked-view
# react-native-nitro-modules is a peerDependency; your app already has it.
```

Then add the 4 files below, run codegen, wire native build files, and link into your app.

## 4. The 4 files you write by hand

### 4a. `src/MaskedView.nitro.ts` — the spec

```ts
import type {
  HybridView,
  HybridViewProps,
  HybridViewMethods,
} from 'react-native-nitro-modules'

export interface MaskedViewProps extends HybridViewProps {
  // iOS ignores this; Android uses it to enable animated masks via software layer.
  androidRenderingMode: 'hardware' | 'software'
}

export interface MaskedViewMethods extends HybridViewMethods {}

export type MaskedView = HybridView<MaskedViewProps, MaskedViewMethods>
```

### 4b. `src/index.tsx` — host component + wrapper that keeps the `maskElement` API

```tsx
import React from 'react'
import { View, StyleSheet, type ViewProps } from 'react-native'
import { getHostComponent } from 'react-native-nitro-modules'
import type { MaskedViewProps, MaskedViewMethods } from './MaskedView.nitro'
// NOTE: nitrogen generates this config JSON during `nitro-codegen`. It prints the exact
// path after running. It's typically under nitrogen/generated/shared/json/.
import MaskedViewConfig from '../nitrogen/generated/shared/json/MaskedViewConfig.json'

const NitroMaskedView = getHostComponent<MaskedViewProps, MaskedViewMethods>(
  'MaskedView',
  () => MaskedViewConfig
)

export interface PublicMaskedViewProps extends ViewProps {
  /** React element rendered and applied as the mask for the children. */
  maskElement: React.ReactElement
  /** Android: 'software' enables animated masks. Default 'hardware'. */
  androidRenderingMode?: 'hardware' | 'software'
  children?: React.ReactNode
}

export function MaskedView({
  maskElement,
  children,
  androidRenderingMode = 'hardware',
  ...viewProps
}: PublicMaskedViewProps) {
  // IMPORTANT: the mask MUST be the first child. The native side keys off child index 0.
  return (
    <NitroMaskedView androidRenderingMode={androidRenderingMode} {...viewProps}>
      <View pointerEvents="none" style={StyleSheet.absoluteFill}>
        {maskElement}
      </View>
      {children}
    </NitroMaskedView>
  )
}

export default MaskedView
```

### 4c. `ios/HybridMaskedView.swift`

```swift
import UIKit

class HybridMaskedView: HybridMaskedViewSpec {
  // Prop (ignored on iOS — UIKit masks on the GPU regardless).
  var androidRenderingMode: String = "hardware"

  // The native view Nitro mounts the JSX children into.
  var view: UIView = MaskContainerView()
}

/// First child added becomes the layer mask; the rest render as normal content.
private final class MaskContainerView: UIView {
  private var didAssignMask = false

  override func didAddSubview(_ subview: UIView) {
    super.didAddSubview(subview)
    // The first mounted child is the mask. Assigning `maskView` removes `subview`
    // from `subviews` and uses it as the alpha mask; subsequent children stay as content.
    guard !didAssignMask else { return }
    didAssignMask = true
    maskView = subview
  }

  // POC scope: mask is assumed static. For production, handle mask re-mount / reorder /
  // unmount (mirror the Fabric index-based approach: index 0 = mask).
}
```

### 4d. `android/src/main/java/.../HybridMaskedView.kt`

> Put it under the package matching your `nitro.json` `androidNamespace`
> (e.g. `com.margelo.nitro.maskedview`). Requires the React Native Android deps on the
> classpath (you get them via the app / autolinking). `ReactViewGroup` comes from
> `com.facebook.react:react-android`.

```kotlin
package com.margelo.nitro.maskedview

import android.content.Context
import android.graphics.Bitmap
import android.graphics.Canvas
import android.graphics.Paint
import android.graphics.PorterDuff
import android.graphics.PorterDuffXfermode
import android.view.View
import com.facebook.react.views.view.ReactViewGroup
import com.margelo.nitro.NitroModules

class HybridMaskedView : HybridMaskedViewSpec() {
  // Nitro provides an application context. If theming/styling looks off, swap for the
  // ThemedReactContext (confirm how to obtain it under Nitro for your RN version).
  private val container = MaskContainerView(
    NitroModules.applicationContext ?: throw IllegalStateException("No context")
  )

  override var androidRenderingMode: String = "hardware"
    set(value) {
      field = value
      container.setRenderingMode(value)
    }

  override val view: View
    get() = container
}

/** Direct Kotlin port of the original RNCMaskedView.java masking logic. */
private class MaskContainerView(context: Context) : ReactViewGroup(context) {
  private var bitmapMask: Bitmap? = null
  private var bitmapMaskInvalidated = false
  private val paint = Paint(Paint.ANTI_ALIAS_FLAG)
  private val porterDuffXferMode = PorterDuffXfermode(PorterDuff.Mode.DST_IN)
  private var renderingMode = View.LAYER_TYPE_HARDWARE

  override fun dispatchDraw(canvas: Canvas) {
    super.dispatchDraw(canvas)
    if (bitmapMaskInvalidated) {
      updateBitmapMask()
      bitmapMaskInvalidated = false
    }
    bitmapMask?.let {
      setLayerType(renderingMode, paint)
      paint.xfermode = porterDuffXferMode
      canvas.drawBitmap(it, 0f, 0f, paint)
      paint.xfermode = null
    }
  }

  override fun onDescendantInvalidated(child: View, target: View) {
    super.onDescendantInvalidated(child, target)
    if (!bitmapMaskInvalidated) {
      val maskView = getChildAt(0)
      if (maskView != null && maskView == child) {
        bitmapMaskInvalidated = true
      }
    }
    invalidate()
  }

  override fun onLayout(changed: Boolean, l: Int, t: Int, r: Int, b: Int) {
    super.onLayout(changed, l, t, r, b)
    if (changed) bitmapMaskInvalidated = true
  }

  override fun onAttachedToWindow() {
    super.onAttachedToWindow()
    bitmapMaskInvalidated = true
  }

  private fun updateBitmapMask() {
    val maskView = getChildAt(0) ?: return
    maskView.visibility = View.VISIBLE
    bitmapMask?.recycle()
    bitmapMask = getBitmapFromView(maskView)
    maskView.visibility = View.INVISIBLE
  }

  private fun getBitmapFromView(view: View): Bitmap? {
    view.layout(0, 0, view.measuredWidth, view.measuredHeight)
    if (view.measuredWidth <= 0 || view.measuredHeight <= 0) return null
    val bitmap = Bitmap.createBitmap(
      view.measuredWidth, view.measuredHeight, Bitmap.Config.ARGB_8888
    )
    view.draw(Canvas(bitmap))
    return bitmap
  }

  fun setRenderingMode(mode: String) {
    renderingMode =
      if (mode == "software") View.LAYER_TYPE_SOFTWARE else View.LAYER_TYPE_HARDWARE
  }
}
```

## 5. `nitro.json` — autolinking entry

```json
{
  "$schema": "https://nitro.margelo.com/nitro.schema.json",
  "cxxNamespace": ["maskedview"],
  "ios": { "iosModuleName": "NitroMaskedView" },
  "android": {
    "androidNamespace": ["maskedview"],
    "androidCxxLibName": "NitroMaskedView"
  },
  "autolinking": {
    "MaskedView": {
      "swift": "HybridMaskedView",
      "kotlin": "HybridMaskedView"
    }
  }
}
```

## 6. Generate + wire native build

```sh
npx nitro-codegen        # generates ShadowNode, specs, MaskedViewConfig.json, +autolinking files
```

- **iOS podspec** — add near the bottom (before/inside the Pod::Spec block per Nitro docs):
  ```ruby
  load 'nitrogen/generated/ios/NitroMaskedView+autolinking.rb'
  add_nitrogen_files(s)
  ```
  Then `cd <app>/ios && pod install`.

- **Android `build.gradle`** (library) — apply the generated autolinking gradle:
  ```groovy
  apply plugin: 'com.android.library'
  apply plugin: 'org.jetbrains.kotlin.android'
  apply from: '../nitrogen/generated/android/NitroMaskedView+autolinking.gradle'
  ```

## 7. Link into your app + validate

1. Add the package to your app (already has `react-native-nitro-modules` + New Arch):
   `yarn add file:../react-native-nitro-masked-view` (or `npm link`).
2. iOS: `pod install`. Android: gradle sync.
3. Render this and run on **both** an iOS simulator and an Android emulator:

```tsx
import { MaskedView } from 'react-native-nitro-masked-view'
import { Text, View } from 'react-native'

export function Demo() {
  return (
    <MaskedView
      style={{ flex: 1 }}
      maskElement={
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
          <Text style={{ fontSize: 60, fontWeight: 'bold' }}>MASKED</Text>
        </View>
      }
    >
      <View style={{ flex: 1, backgroundColor: 'tomato' }} />
      <View style={{ flex: 1, backgroundColor: 'dodgerblue' }} />
    </MaskedView>
  )
}
```

### Pass / fail criteria

- **PASS:** you see the word "MASKED" filled with the tomato/blue content (content clipped to
  the text shape) on both platforms → children mount into the Nitro view in order; commit to Nitro.
- **iOS shows nothing / content unclipped:** children probably aren't landing in your `view`, or
  not in order → apply the **fallback** (mask as dedicated prop/nested view), re-test.
- **Android shows nothing:** check `getChildAt(0)` returns the mask and `dispatchDraw` runs;
  Android logic is proven, so this usually means children aren't being added to the ViewGroup.

## 8. Known POC limitations to harden later

- iOS `MaskContainerView` assumes a **static mask** (assigns once). Handle mask re-mount /
  reorder / unmount for production (mirror Fabric's index-based `mountChildComponentView`).
- Confirm the correct **Android Context** under Nitro (application vs ThemedReactContext) if
  styling/measurement looks wrong.
- Verify Nitro accepts the **string-literal union** prop type; if not, use `string` and validate
  in native code.
- Double-check the **generated config import path** in `src/index.tsx` against what
  `nitro-codegen` prints.

## 9. Decision recap

- **In-house, New-Arch-only, RN ≥ 0.78** → Nitro (Swift/Kotlin) is a good fit; the usual
  compat/dependency objections don't apply to you.
- **Android is low-risk** (1:1 Kotlin port). **iOS child handling is the only real unknown** —
  this POC exists to settle it cheaply.
- If the POC fails and you don't want the API change, the **reverted Fabric PR (`b5dc9d0`)** is a
  proven Obj-C++/Java fallback that also gives a New-Arch component.
