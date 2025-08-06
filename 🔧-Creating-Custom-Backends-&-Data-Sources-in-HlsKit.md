HlsKit's modern API allows developers to extend video processing capabilities by implementing their own **custom backends** and **data sources**, leveraging two core traits:

* [VideoProcessingBackend](https://github.com/like-engels/hlskit-rs/blob/develop/hlskit-rs/src/traits/video_processing_backend.rs)
* [VideoValidatable](https://github.com/like-engels/hlskit-rs/blob/develop/hlskit-rs/src/traits/video_validatable.rs)

This guide explains how to integrate your own structs or enums into the `VideoProcessor<B, S>` pipeline.

---

## 🧱 Trait: `VideoValidatable`

This trait validates a custom data source and produces a usable video input path.

```rust
pub trait VideoValidatable {
    fn validate(&self) -> Result<VideoInputPathGuard, VideoValidatableErrors>;
}
```

### 🔐 Struct: `VideoInputPathGuard`

```rust
pub struct VideoInputPathGuard {
    pub path: String,
    pub temp_file: Option<tempfile::NamedTempFile>,
}
```

This acts as the output of validation. It provides a filesystem path (possibly from a temp file) to be used in backend pipelines.

### ✅ Example: Built-in `VideoInputType`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum VideoInputType {
    InMemoryFile(Vec<u8>),
    FilePath(String),
}

impl VideoValidatable for VideoInputType {
    fn validate(&self) -> Result<VideoInputPathGuard, VideoValidatableErrors> {
        // Performs validation, magic byte checks, temp file creation...
    }
}
```

You can implement this trait on your own types, e.g. a custom `NetworkStreamInput` or `SecureStorageVideo`.

---

## 🛠 Trait: `VideoProcessingBackend`

This trait handles how each profile in the output should be processed. Implement it to support a custom processing engine.

```rust
pub trait VideoProcessingBackend {
    fn process_profile(
        &self,
        input: String,
        profile: &HlsVideoProcessingSettings,
        output_dir: &Path,
        stream_index: i32,
        encryption: Option<&VideoProcessorEncryptionSettings>,
    ) -> impl Future<Output = Result<HlsVideoResolution, HlsKitError>>;
}
```

### 📦 Example: `FfmpegBackend`

```rust
#[derive(Default)]
pub struct FfmpegBackend;

impl VideoProcessingBackend for FfmpegBackend {
    async fn process_profile(...) -> Result<HlsVideoResolution, HlsKitError> {
        // Build FFmpeg command and execute it
        // Parse results and return HlsVideoResolution
    }
}
```

### 🌊 Example: `GStreamerBackend`

```rust
#[derive(Default)]
pub struct GStreamerBackend;

impl VideoProcessingBackend for GStreamerBackend {
    async fn process_profile(...) -> Result<HlsVideoResolution, HlsKitError> {
        // Build GStreamer pipeline and execute it
        // Parse results and return HlsVideoResolution
    }
}
```

---

## 📄 Integration in `VideoProcessor`

The processor allows injecting your types directly:

```rust
let result = VideoProcessor::<MyBackend, MyInputType>::new()
    .with_video_input(MyInputType::from(...))
    .with_output_profiles(profiles)
    .process_video()
    .await?;
```

### Requirements

* `MyBackend` must implement `VideoProcessingBackend + Default`
* `MyInputType` must implement `VideoValidatable + Default`

---

## 🧠 Tips for Implementers

* Validate paths and contents early inside `validate()`
* Ensure segment and playlist files follow the required HLS format
* Use `tempfile` to manage temp input/output safely
* Implement `Default` for your backend and input types to ensure compatibility

---

## 🧪 Testing Your Implementation

Use HlsKit’s built-in tools like `read_playlist_and_segments(...)` to load test outputs into memory and verify HLS output quality.

---

You can now extend HlsKit with:

* Custom streaming or secure inputs (e.g. `VideoInputType::FromS3(String)`)
* Hardware-accelerated backends
* Domain-specific encoding pipelines