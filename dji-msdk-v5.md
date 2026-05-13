---
name: dji-msdk-v5
description: >
  DJI Mobile SDK V5 for Android knowledge base. Covers SDK architecture, Key-Value
  reactive system, 30+ manager interfaces, video/camera streams, live streaming
  (RTMP/RTSP/RTMPS), waypoint missions, intelligent flight, RTK, perception,
  fly safety, RootEncoder integration for custom RTMPS streaming, and localhost
  RTMP relay patterns for dual-app drone operation.
inclusion: manual
---

# DJI Mobile SDK V5 for Android — Knowledge Base

## Overview

- **SDK:** DJI Mobile SDK V5 for Android
- **Version:** 5.17.0
- **License:** DJI EULA (SDK); MIT (sample code); LGPLv2.1 (FFmpeg, dynamically linked)
- **Min Android API:** 21 (Android 5.0+)
- **Language:** Kotlin and Java
- **Architecture:** Key-Value reactive model with Manager-based subsystems

### Supported Aircraft

Mavic 3TA, Matrice 400, Matrice 4D Enterprise Series, DJI Mini 4 Pro, Matrice 4 Enterprise Series, H30 Series, DJI Mini 3 Pro, DJI Mini 3, Mavic 3 Enterprise Series, M30 Series, M300 RTK, Matrice 350 RTK.

---

## Gradle Dependencies

```groovy
implementation 'com.dji:dji-sdk-v5-aircraft:5.17.0'
compileOnly 'com.dji:dji-sdk-v5-aircraft-provided:5.17.0'
runtimeOnly 'com.dji:dji-sdk-v5-networkImp:5.17.0'
```

Without `dji-sdk-v5-networkImp`, network features are disabled but hardware control still works.

---

## Core Architecture

### SDKManager (Entry Point)

```kotlin
SDKManager.getInstance().init(context, object : SDKManagerCallback {
    override fun onRegisterSuccess() { /* API key validated */ }
    override fun onRegisterFailure(error: IDJIError) { /* invalid key */ }
    override fun onProductConnect(productId: Int) { /* drone connected */ }
    override fun onProductDisconnect(productId: Int) { /* drone disconnected */ }
    override fun onInitProcess(event: DJISDKInitEvent, totalProcess: Int) {
        if (event == DJISDKInitEvent.INITIALIZE_COMPLETE) {
            SDKManager.getInstance().registerApp()
        }
    }
})
```

### Key-Value System

The primary data access pattern. All hardware interactions go through `KeyManager`:

```kotlin
// Listen for product type changes
ProductKey.KeyProductType.create().listen(this) { productType ->
    // fires when drone connects/disconnects
}

// Get a value
KeyManager.getInstance().getValue(CameraKey.KeyExposureMode.create(), callback)

// Set a value
KeyManager.getInstance().setValue(CameraKey.KeyExposureMode.create(), ExposureMode.AUTO, callback)

// Execute an action
KeyManager.getInstance().performAction(FlightControllerKey.KeyStartTakeoff.create(), callback)
```

**Key families:** CameraKey, FlightControllerKey, GimbalKey, RemoteControllerKey, BatteryKey, AirLinkKey, ProductKey, and 20+ more.

### Manager Access Patterns

```kotlin
SDKManager.getInstance()
KeyManager.getInstance()
MediaDataCenter.getInstance().videoStreamManager
MediaDataCenter.getInstance().cameraStreamManager
MediaDataCenter.getInstance().mediaManager
MediaDataCenter.getInstance().liveStreamManager
WaypointMissionManager.getInstance()
LDMManager.getInstance()
```

---

## Video & Camera Stream

```kotlin
// Display drone camera on a SurfaceView
val cameraStreamManager = MediaDataCenter.getInstance().cameraStreamManager
cameraStreamManager.putCameraStreamSurface(
    ComponentIndexType.LEFT_OR_MAIN,
    surfaceView.holder.surface,
    width, height,
    ICameraStreamManager.ScaleType.CENTER_INSIDE
)

// Receive NV21 frames for custom processing
cameraStreamManager.addFrameListener(
    ComponentIndexType.LEFT_OR_MAIN,
    FrameFormat.NV21,
    frameListener
)
```

**Critical:** `putCameraStreamSurface` must be called in `surfaceChanged` (not `surfaceCreated`) where real dimensions are available. Gate behind SDK registration completion.

---

## Live Streaming (Built-in)

Built-in `ILiveStreamManager` supports RTMP, RTSP, GB28181, and Agora — but **NOT RTMPS**. For RTMPS (TLS), use a custom pipeline with RootEncoder.

---

## Custom RTMPS Streaming with RootEncoder

### Direct Mode (NV21 frames from DJI SDK)

```kotlin
// Pipeline: DJI NV21 frames → BufferVideoSource(NV21) → H.264 encoder → RTMPS
val videoSource = BufferVideoSource(BufferVideoSource.Format.NV21, bitrate)
val stream = GenericStream(context, connectChecker, videoSource, MicrophoneSource())

stream.prepareVideo(width, height, bitrate, fps, iFrameInterval, rotation = 0)
stream.prepareAudio(32000, false, 64000)

// CRITICAL: Lock GL to no rotation — without this, RootEncoder applies 270 degrees
stream.getGlInterface().forceOrientation(OrientationForced.LANDSCAPE)

stream.startStream(rtmpsUrl)

// Feed frames from DJI callback
cameraStreamManager.addFrameListener(cameraIndex, FrameFormat.NV21) { data, offset, length, w, h, _ ->
    val frame = if (offset == 0 && length == data.size) data else data.copyOfRange(offset, offset + length)
    videoSource.setBuffer(frame)
}
```

**Why `forceOrientation(LANDSCAPE)` is critical:** RootEncoder's `prepareVideo(rotation=0)` internally calls `setCameraOrientation(270)` — designed for device camera sensors mounted at 270 degrees. For DJI drone frames (already correctly oriented), this rotates the output 90 degrees CCW. `forceOrientation(LANDSCAPE)` locks the GL layer to zero rotation.

**Why NV21 over H.264 passthrough:** `BufferVideoSource.Format.H264` is NOT a true passthrough — it decodes to YUV then re-encodes (full decode+re-encode cycle). NV21 feeds directly into the encoder with no decode step.

**StreamInfo.frameRate warning:** On DJI Mini 3 Pro, `StreamInfo.frameRate` returns `192` (raw sensor register, not actual FPS). Never use it — always use a hardcoded FPS value.

### Relay Mode (Localhost RTMP → RTMPS passthrough)

For scenarios where DJI Fly/Pilot must control the drone (USB exclusivity), run a local RTMP server and forward to RTMPS:

```kotlin
// Use RtmpClient directly — NO GenericStream, NO GL context, works in background
val client = RtmpClient(connectChecker)
client.setVideoCodec(VideoCodec.H264)
client.setOnlyVideo(true)
client.setVideoResolution(1920, 1080)

// Set SPS/PPS from parsed AVCDecoderConfigurationRecord (raw bytes, NO start codes)
client.setVideoInfo(ByteBuffer.wrap(rawSps), ByteBuffer.wrap(rawPps), null)

// Connect to RTMPS destination
client.connect(rtmpsUrl)

// Forward video frames (Annex-B format WITH start codes)
val info = MediaCodec.BufferInfo().apply {
    offset = 0; size = annexBData.size
    presentationTimeUs = timestampMs * 1000L
    flags = if (isKeyFrame) MediaCodec.BUFFER_FLAG_KEY_FRAME else 0
}
client.sendVideo(ByteBuffer.wrap(annexBData), info)
```

**CRITICAL: Never use GenericStream for relay/passthrough.** `GenericStream` creates a GL surface tied to the activity window. When the activity is backgrounded (essential for relay — pilot needs DJI Fly in foreground), the GL context is invalidated and the app crashes. `RtmpClient` uses no GL — just socket I/O on its own thread.

**Format rules:**
- `setVideoInfo(sps, pps, vps)` — raw NAL unit bytes WITHOUT `00 00 00 01` start codes
- `sendVideo(buffer, info)` — Annex-B format WITH `00 00 00 01` start codes before each NAL unit

---

## RTMP Ingest Server (Localhost Relay)

When building a local RTMP server to receive from DJI Fly/Pilot:

### RTMP Acknowledgement Flow Control

The server MUST send Acknowledgement messages (RTMP type 3) after receiving every `windowAckSize` bytes. Without this, DJI Fly throttles its send rate to 80-400 kbps thinking the server is overwhelmed.

```kotlin
// After reading chunk data
totalBytesReceived += bytesRead
if (totalBytesReceived - lastAckSent >= windowAckSize) {
    lastAckSent = totalBytesReceived
    sendAcknowledgement(output, totalBytesReceived.toInt())
}
```

### FLV Video Tag Format (from DJI Fly/Pilot)

```
Byte 0: [frame_type(4 bits) | codec_id(4 bits)]
         codec_id 7 = H.264 (AVC)
         codec_id 12 = H.265 (HEVC)
         frame_type 1 = keyframe, 2 = inter frame
Byte 1: packet_type
         0 = sequence header (AVCDecoderConfigurationRecord)
         1 = NALU data (AVCC format — length-prefixed)
         2 = end of sequence
Bytes 2-4: composition time offset (3 bytes, signed)
Bytes 5+: codec-specific data
```

### AVCDecoderConfigurationRecord Parsing

```
[version(1)][profile(1)][compat(1)][level(1)][lengthSizeMinusOne(1)]
[numSPS & 0x1F(1)][spsLength(2)][spsData...][numPPS(1)][ppsLength(2)][ppsData...]
```

Skip first 5 bytes, then read SPS count (& 0x1F), 2-byte length, SPS bytes, PPS count, 2-byte length, PPS bytes.

### AVCC to Annex-B Conversion

DJI Fly sends NALU data in AVCC format (4-byte big-endian length prefix per NAL unit). Convert to Annex-B (replace length prefix with `00 00 00 01` start code):

```kotlin
fun avccToAnnexB(avcc: ByteArray): ByteArray? {
    val output = mutableListOf<Byte>()
    var offset = 0
    while (offset + 4 <= avcc.size) {
        val naluLen = (avcc[offset] shl 24) or (avcc[offset+1] shl 16) or
                     (avcc[offset+2] shl 8) or avcc[offset+3]
        offset += 4
        if (naluLen <= 0 || offset + naluLen > avcc.size) break
        output.addAll(byteArrayOf(0, 0, 0, 1).toList())
        output.addAll(avcc.slice(offset until offset + naluLen))
        offset += naluLen
    }
    return if (output.isNotEmpty()) output.toByteArray() else null
}
```

---

## USB Connection Architecture

### USB Accessory Framework

The DJI controller (N3, RC Plus, RC Pro) acts as the **USB host**. The Android phone/tablet acts as the **USB accessory**. The SDK internally calls `UsbManager.openAccessory()` for exclusive access.

**Android's USB accessory API is inherently exclusive** — only one app can hold the file descriptor. Two DJI SDK apps cannot coexist on the same controller.

### On RC Pro/RC Plus (Internal Controllers)

There is no USB — the connection is internal to the Android OS running on the controller. The DJI SDK still claims exclusive access at the process level. `SDKManager.destroy()` does NOT release the connection on these controllers.

### Multi-Controller (Enterprise Drones Only)

Enterprise drones (M30, M300 RTK, M350 RTK) support dual-controller. Each controller has its own independent radio link. The drone air unit duplicates the video stream to both. Consumer drones (Mini 3/4 Pro, Air 3) do NOT support this.

### DJI Official Position

"DJI Pilot 2 and 3rd party app cannot control the aircraft simultaneously. You have to force stop the official app if you want to use a MSDK app."

---

## SDK Initialisation — Deferred Pattern

### The Problem

If `SDKManager.init()` runs in `Application.onCreate()`, it claims the drone connection immediately — even if the user wants relay mode (where DJI Fly needs the connection).

### The Solution

Defer SDK init to a loading screen that only runs when the user explicitly chooses to use the DJI SDK:

```kotlin
// Application.onCreate() — do NOT init SDK here
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // SDK init is deferred — only triggered when user selects direct mode
    }
}

// SdkLoadingActivity — init SDK with splash screen
class SdkLoadingActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_sdk_loading)
        msdkManagerVM.lvRegisterState.observe(this) { (success, _) ->
            startActivity(Intent(this, LiveStreamActivity::class.java))
            finish()
        }
        msdkManagerVM.initMobileSDK(applicationContext)
    }
}
```

**Why not init in Application.onCreate():** Claims drone connection even in relay mode, preventing DJI Fly from connecting on ALL controller types (USB and internal).

**Why not init in LiveStreamActivity.onCreate():** DJI UX SDK widgets (TopBarPanelWidget, CameraControlsWidget) access SDK singletons during layout inflation — before your code runs. Crashes with NPE.

---

## Local Data Mode (LDM)

Prevents DJI SDK from transmitting telemetry to DJI servers:

```kotlin
LDMManager.getInstance().enableLDM(
    context,
    object : CompletionCallback {
        override fun onSuccess() { }
        override fun onFailure(error: IDJIError) { }
    },
    LDMExemptModule.MSDK_INIT_AND_REGISTRATION // allow registration network call
)
```

LDM does NOT affect USB connection, video pipeline, or Key-Value system — only blocks network telemetry.

---

## Common Pitfalls & Solutions

| Pitfall | Solution |
|---|---|
| `Helper.install()` in `onCreate()` crashes | Keep in `attachBaseContext()` with try-catch — loads native JNI classes |
| `putCameraStreamSurface` with zero dimensions | Call in `surfaceChanged`, not `surfaceCreated` |
| `addFrameListener` throws `DJICheckException` | Always call `removeFrameListener` first |
| Surface destroyed when view goes GONE | Set VISIBLE first, defer to `surfaceCreated` callback |
| `StreamInfo.frameRate` returns 192 | Never use — hardcode FPS (e.g., 30) |
| RootEncoder rotates output 90 degrees | Call `forceOrientation(LANDSCAPE)` after `prepareVideo` |
| GenericStream crashes in background | Use `RtmpClient` directly for relay/passthrough |
| DJI Fly throttles to low bitrate | Send RTMP Acknowledgement messages every 2.5 MB |
| `setVideoInfo` with start codes | Pass raw NAL bytes WITHOUT `00 00 00 01` prefix |
| `sendVideo` without start codes | Pass Annex-B format WITH `00 00 00 01` prefix |
| `network_security_config.xml` domain-config | Removes ALL domain-config — RootEncoder's ktor TLS is incompatible |
| Foreground service crash on Android 12+ | Start service BEFORE `moveTaskToBack` |
| `FOREGROUND_SERVICE_DATA_SYNC` missing | Required on Android 14+ (targetSDK 35) for dataSync services |

---

## Network Security Config (RootEncoder TLS Limitation)

RootEncoder's ktor-based TLS client uses a non-hostname-aware `checkServerTrusted` method. Any `<domain-config>` entry in `network_security_config.xml` forces Android's `RootTrustManager` into hostname-aware mode globally, breaking ALL TLS connections:

```xml
<!-- CORRECT: base-config only, no domain-config -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
</network-security-config>
```

**Never add `<domain-config>` entries while using RootEncoder for RTMPS.** Certificate pinning must wait until RootEncoder upgrades its TLS or you migrate to OkHttp.

Also: `src/debug/res/xml/` overrides `src/main/` — fix BOTH variants.

---

## Android Threading Rules

| Component | Required Thread |
|---|---|
| `GenericStream` creation | Main thread (creates SurfaceTexture + GL context) |
| `MediaCodec` configure/start | Main thread or thread with Looper |
| `MicrophoneSource` / `AudioRecord` | Main thread |
| `GenericStream.startStream()` | Main thread (accesses encoder/GL state) |
| `GenericStream.stopStream()` | Main thread |
| `RtmpClient.connect()` | Any thread (async, uses internal thread) |
| `RtmpClient.sendVideo()` | Any thread (thread-safe, internal queue) |
| `BufferVideoSource.setBuffer()` | Any thread (enqueues to BlockingQueue) |
| Socket I/O | Background thread (blocking) |
| `KeyManager.get/set/listen` | Any thread (SDK handles internally) |

---

## Build Configuration Notes

- `applicationId` must match the DJI developer portal registration — mismatch causes `REQUEST_HANDLER_NOT_FOUND`
- `buildConfig true` required in `buildFeatures` for `BuildConfig` field access
- `FileProvider` authority: use `${applicationId}.fileProvider` (never hardcode)
- `extractNativeLibs="true"` required in manifest for DJI native libraries
- NDK filter: `arm64-v8a` only (DJI SDK doesn't support 32-bit)
- ProGuard: keep `dji.**`, `com.dji.**`, `djimrtc.**`, `com.cySdkyc.**`, `com.pedro.**`
