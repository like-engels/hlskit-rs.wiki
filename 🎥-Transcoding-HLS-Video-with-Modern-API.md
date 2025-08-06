The Zenpulse API is a modular, builder-style interface for building customizable video processing pipelines using native or CLI backends. It provides fine-grained control and is feature-gated under `zenpulse-api`.

---

## 🧱 Struct: `VideoProcessor<B, S>`

```rust
pub struct VideoProcessor<B, S>
where
    B: VideoProcessingBackend + Default,
    S: VideoValidatable + Default
```

### Fields

* `input_video_path: S`: Defines the video input source (file path or in-memory).
* `output_profiles: Vec<HlsVideoProcessingSettings>`: List of desired output resolutions and settings.
* `encryption_string: Option<VideoProcessorEncryptionSettings>`: Optional AES-128 encryption.
* `backend: B`: Backend used for processing (e.g., FFmpeg or GStreamer).

### Traits

* `VideoProcessingBackend`: Implemented by processing backends like `FfmpegBackend`, `GStreamerBackend`.
* `VideoValidatable`: Used for input validation and temp file handling.

---

## 🧰 Builder API Methods

### `::new()`

Initializes a default `VideoProcessor`.

```rust
let processor = VideoProcessor::<FfmpegBackend, VideoInputType>::new();
```

### `.with_video_input(video: S)`

Sets the input source.

```rust
.with_video_input(VideoInputType::FilePath("src/sample.mp4".into()))
```

### `.with_output_profiles(profiles: Vec<HlsVideoProcessingSettings>)`

Sets the target output resolutions.

```rust
.with_output_profiles(output_profiles)
```

### `.with_encryption(settings: VideoProcessorEncryptionSettings)`

Applies AES-128 encryption to output segments.

```rust
.with_encryption(VideoProcessorEncryptionSettings { ... })
```

### `.with_backend(backend: B)`

Overrides the backend (optional—default is inferred).

```rust
.with_backend(FfmpegBackend)
```

---

## 🌀 `process_video()`

```rust
pub async fn process_video(&self) -> Result<HlsVideo, HlsKitError>
```

### Description

Begins video processing using the configured input, output profiles, backend, and encryption. This is the final step of the pipeline.

### Returns

* `Ok(HlsVideo)`: Final HLS master + variants.
* `Err(HlsKitError)`: On failure (invalid input, IO, backend error, etc).

---

## 📂 Example: Processing from File Path (GStreamer)

```rust
let result = VideoProcessor::<GStreamerBackend, VideoInputType>::new()
    .with_video_input(VideoInputType::FilePath("src/sample.mp4".into()))
    .with_output_profiles(output_profiles)
    .process_video()
    .await?;
```

---

## 🧠 Example: Processing from In-Memory File (FFmpeg)

```rust
let buffer = std::fs::read("src/sample.mp4")?;

let result = VideoProcessor::<FfmpegBackend, VideoInputType>::new()
    .with_video_input(VideoInputType::InMemoryFile(buffer))
    .with_output_profiles(output_profiles)
    .process_video()
    .await?;
```

---

## 🔐 Example: With Encryption

```rust
let encryption = VideoProcessorEncryptionSettings::from_key_file(
    "keys/key.key".into(),
    "https://example.com/hls/key.key".into(),
    Some("000102030405060708090a0b0c0d0e0f".into()),
)?;

let result = VideoProcessor::<FfmpegBackend, VideoInputType>::new()
    .with_video_input(VideoInputType::FilePath("src/sample.mp4".into()))
    .with_output_profiles(output_profiles)
    .with_encryption(encryption)
    .process_video()
    .await?;
```

---

## 🔁 Backend Options

* `FfmpegBackend` — Uses FFmpeg for transcoding (CLI).
* `GStreamerBackend` — Uses GStreamer pipeline (CLI).

---

## 📌 Notes

* This API is only available under the `zenpulse-api` feature flag.
* Output is written to a temporary folder and then returned in-memory.
* Automatically cleans up temporary files.
* Ideal for embedding HLS processing in services or async workflows.