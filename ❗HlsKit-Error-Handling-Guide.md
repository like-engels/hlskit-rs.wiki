All operations in HlsKit may result in a structured error type: `HlsKitError`. This document outlines all variants of `HlsKitError` and the related sub-errors it encapsulates.

---

## 🧩 `HlsKitError`

```rust
#[derive(Error, Debug)]
pub enum HlsKitError { ... }
```

### Variants

#### 📂 IO Errors

```rust
#[error(transparent)]
IO(#[from] std::io::Error)
```

Wraps low-level file or IO system errors.

---

#### 🎞 FFmpeg Backend Errors

```rust
#[error(transparent)]
FFMPEGBUILDER(#[from] FfmpegCommandBuilderError)
```

Raised during FFmpeg command construction or execution.

```rust
#[error("[HlsKit] Failed to spawn Ffmpeg: {error:?}")]
FfmpegError { error: String }
```

Explicit failure while spawning or executing FFmpeg.

---

#### 🎬 GStreamer Backend Errors

```rust
#[error(transparent)]
GSTREAMERBUILDER(#[from] GStreamerCommandBuilderError)
```

Raised during GStreamer command construction or validation.

```rust
#[error("[HlsKit] Failed to spawn GStreamer: {error:?}")]
GstreamerError { error: String }
```

Raised if GStreamer CLI or process fails.

---

#### 📼 Video Validation Errors

```rust
#[error(transparent)]
VideoValidationError(#[from] VideoValidatableErrors)
```

Occurs when input validation fails (bad format, empty file, etc).

```rust
#[error("File {file_path:?} not found")]
FileNotFound { file_path: String }
```

Path-based lookup failed to find the input file.

---

#### ⚙️ Video Processing Errors

```rust
#[error(transparent)]
VideoProcessingError(#[from] VideoProcessingErrors)
```

For logical issues during pipeline setup (e.g., missing output paths).

```rust
#[error("Something went wrong while executing the command: {error:?}")]
CommandExecutionError { error: String }
```

Indicates unexpected runtime failure in command execution.

---

## 🔍 Sub-Errors

### `VideoValidatableErrors`

Used when validating input sources.

```rust
InvalidFormat
EmptyVideoInput
InvalidVideoInput { error: String }
FileNotFound
```

### `VideoProcessingErrors`

Raised during output generation logic.

```rust
MissingOutputPath
UnsupportedBitrate
```

### `FfmpegCommandBuilderError`

Detailed failure during FFmpeg CLI assembly.

```rust
ConfigurationError(String)
BuildError(String)
Io(std::io::Error)
ConversionError(String)
InternalStateError(String)
FfmpegSettingError(String)
```

### `GStreamerCommandBuilderError`

Error during GStreamer pipeline assembly.

```rust
InvalidDimensions(String)
InvalidBitrate(String)
InvalidConfig(String)
MissingInput
MissingOutput
```

### Optional: `FfmpegAPIError`

```rust
#[cfg(feature = "native-bindings")]
#[error(transparent)]
FfmpegAPIError(#[from] Error)
```

Raised from native FFmpeg binding layer (only enabled via `native-bindings`).

---

## 🧠 Notes

* All error types implement `std::error::Error` and are `Send + Sync` compatible.
* In both APIs (legacy and zenpulse), `Result<T, HlsKitError>` is the standard return type.
* Errors are composed and deeply informative to help diagnose exact pipeline issues.