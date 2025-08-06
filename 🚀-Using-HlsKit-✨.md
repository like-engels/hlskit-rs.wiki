# 📘 Using HlsKit

HlsKit provides two APIs for video processing workflows:

* A **legacy API** designed for simplicity.
* A **modern, extensible API** (called `zenpulse-api`) enabled via the `zenpulse-api` feature flag.

Both APIs offer tools for converting input video files into HTTP Live Streaming (HLS) content with multiple resolutions, and optionally support encryption.

---

## 🛠 Legacy API (Stable)

The legacy API exposes a set of simple async functions for common operations:

### Example

```rust
let output_profiles = vec![
    HlsVideoProcessingSettings::new((1920, 1080), 28, None, None, FfmpegVideoProcessingPreset::Fast),
    HlsVideoProcessingSettings::new((1280, 720), 28, None, None, FfmpegVideoProcessingPreset::Fast),
    HlsVideoProcessingSettings::new((854, 480), 28, None, None, FfmpegVideoProcessingPreset::Fast),
];

let buffer = std::fs::read("src/sample.mp4")?;

let result = process_video(buffer.clone(), output_profiles.clone()).await?;
let result2 = process_video_from_path("src/sample.mp4", output_profiles.clone()).await?;
```

### Functions

```rust
async fn process_video(input_bytes: Vec<u8>, output_profiles: Vec<HlsVideoProcessingSettings>) -> Result<HlsVideo, HlsKitError>

async fn process_video_from_path(video_path: &str, output_profiles: Vec<HlsVideoProcessingSettings>) -> Result<HlsVideo, HlsKitError>

async fn process_video_with_encrypted_segments(input_bytes: Vec<u8>, output_profiles: Vec<HlsVideoProcessingSettings>, encryption_key_url: String, encryption_key_path: String, iv: Option<String>) -> Result<HlsVideo, HlsKitError>
```

---

## 🚀 Zenpulse API (Modern, Feature-Gated)

Enable the `zenpulse-api` feature to use a more expressive and flexible API with composable builders and backend abstraction:

```toml
[dependencies]
hlskit = { version = "0.3", features = ["zenpulse-api"] }
```

### Example

```rust
let result = VideoProcessor::<FfmpegBackend, VideoInputType>::new()
    .with_video_input(VideoInputType::FilePath("src/sample.mp4".to_string()))
    .with_output_profiles(output_profiles.clone())
    .process_video()
    .await?;

let result2 = VideoProcessor::<GStreamerBackend, VideoInputType>::new()
    .with_video_input(VideoInputType::InMemoryFile(buffer.clone()))
    .with_output_profiles(output_profiles.clone())
    .process_video()
    .await?;
```

### Builder Methods

* `with_video_input(input: VideoInputType)` — sets video source (file or memory)
* `with_output_profiles(profiles: Vec<HlsVideoProcessingSettings>)` — sets target resolutions
* `with_encryption(settings: VideoProcessorEncryptionSettings)` — enables AES-128 encryption
* `with_backend(backend)` — select FFmpeg or GStreamer implementation

### Backends

* `FfmpegBackend`
* `GStreamerBackend`

---

## 🎞 Models Overview

### `HlsVideoProcessingSettings`

Configuration for a single resolution:

```rust
pub struct HlsVideoProcessingSettings {
    pub resolution: (i32, i32),
    pub constant_rate_factor: i32,
    pub audio_codec: HlsVideoAudioCodec,
    pub audio_bitrate: HlsVideoAudioBitrate,
    pub preset: FfmpegVideoProcessingPreset,
}
```

### `HlsVideo`

Holds final video data in HLS format:

```rust
pub struct HlsVideo {
    pub master_m3u8_data: Vec<u8>,
    pub resolutions: Vec<HlsVideoResolution>,
}
```

### `HlsVideoResolution`

A single resolution variant with its own playlist and segments:

```rust
pub struct HlsVideoResolution {
    pub resolution: (i32, i32),
    pub playlist_name: String,
    pub playlist_data: Vec<u8>,
    pub segments: Vec<HlsVideoSegment>,
}
```

### `HlsVideoSegment`

Represents one `.ts` segment:

```rust
pub struct HlsVideoSegment {
    pub segment_name: String,
    pub segment_data: Vec<u8>,
}
```

### Audio Codecs

```rust
pub enum HlsVideoAudioCodec {
    Aac, Mp3, Vorbis
}
```

### Audio Bitrate

```rust
pub enum HlsVideoAudioBitrate {
    Low, Medium, High
}
```

### FFmpeg Presets

```rust
pub enum FfmpegVideoProcessingPreset {
    VerySlow, Slower, Slow, Medium, Fast, Faster, VeryFast, SuperFast, UltraFast
}
```