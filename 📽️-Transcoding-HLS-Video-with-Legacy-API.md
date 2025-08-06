The legacy API is a simple, high-level interface for converting video files into HLS format using a default backend (FFmpeg CLI).

This guide provides detailed explanations and examples for all legacy API functions.

---

## 🔧 `process_video`

```rust
async fn process_video(
    input_bytes: Vec<u8>,
    output_profiles: Vec<HlsVideoProcessingSettings>,
) -> Result<HlsVideo, HlsKitError>
```

### Description

Converts an in-memory video buffer (`.mp4`, `.mkv`, etc.) into an adaptive HLS stream. This function takes raw video data and encodes it into multiple resolutions according to the `output_profiles`.

### Parameters

* `input_bytes`: A `Vec<u8>` containing the raw bytes of a video file.
* `output_profiles`: A list of output settings (`HlsVideoProcessingSettings`) that define the target resolutions, quality, and encoding settings.

### Returns

* `Ok(HlsVideo)`: Contains the encoded HLS master playlist and resolution-specific variants.
* `Err(HlsKitError)`: If encoding fails, an error describing the issue.

### Example

```rust
let buffer = std::fs::read("src/sample.mp4")?;

let output_profiles = vec![
    HlsVideoProcessingSettings::new((1920, 1080), 28, None, None, FfmpegVideoProcessingPreset::Fast),
    HlsVideoProcessingSettings::new((1280, 720), 28, None, None, FfmpegVideoProcessingPreset::Fast),
];

let result = process_video(buffer, output_profiles).await?;
```

---

## 📂 `process_video_from_path`

```rust
async fn process_video_from_path(
    video_path: &str,
    output_profiles: Vec<HlsVideoProcessingSettings>,
) -> Result<HlsVideo, HlsKitError>
```

### Description

Reads a video file directly from disk and processes it into HLS segments and playlists.

### Parameters

* `video_path`: Path to the input video file.
* `output_profiles`: List of resolution/output settings to generate.

### Returns

* `Ok(HlsVideo)`: Processed HLS video data.
* `Err(HlsKitError)`: On read or processing failure.

### Example

```rust
let output_profiles = vec![
    HlsVideoProcessingSettings::new((1280, 720), 28, None, None, FfmpegVideoProcessingPreset::Fast),
    HlsVideoProcessingSettings::new((854, 480), 28, None, None, FfmpegVideoProcessingPreset::Fast),
];

let result = process_video_from_path("src/sample.mp4", output_profiles).await?;
```

---

## 🔐 `process_video_with_encrypted_segments`

```rust
async fn process_video_with_encrypted_segments(
    input_bytes: Vec<u8>,
    output_profiles: Vec<HlsVideoProcessingSettings>,
    encryption_key_url: String,
    encryption_key_path: String,
    iv: Option<String>,
) -> Result<HlsVideo, HlsKitError>
```

### Description

Same as `process_video`, but applies AES-128 encryption to the `.ts` segments. This allows playback only with the associated decryption key.

### Parameters

* `input_bytes`: Raw video data.
* `output_profiles`: Desired output settings.
* `encryption_key_url`: Public URL where players can fetch the decryption key.
* `encryption_key_path`: Path to the encryption key file (16 bytes).
* `iv`: Optional Initialization Vector in hexadecimal (e.g. `"000102030405060708090a0b0c0d0e0f"`).

If `iv` is not provided, a random one will be generated per segment.

### Returns

* `Ok(HlsVideo)`: Encrypted video in HLS format.
* `Err(HlsKitError)`: On failure to encode or encrypt.

### Example

```rust
let buffer = std::fs::read("src/sample.mp4")?;
let key_url = "https://example.com/hls/key.key".to_string();
let key_path = "keys/my-key.key".to_string();

let result = process_video_with_encrypted_segments(
    buffer,
    output_profiles,
    key_url,
    key_path,
    Some("000102030405060708090a0b0c0d0e0f".to_string()),
).await?;
```

---

## 📌 Notes

* All legacy functions internally use FFmpeg’s CLI.
* Audio codec and bitrate can be customized through `HlsVideoProcessingSettings`.
* Returned `HlsVideo` contains:

  * `master_m3u8_data`: The master playlist linking to variant streams.
  * `resolutions`: A list of resolution variants, each with its own `.m3u8` playlist and segments.