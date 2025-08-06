<h2>📖 Welcome to The HlsKit Handbook</h2>
<p><strong>HlsKit</strong> is a modern, Rust-based library designed to make working with streaming media—particularly <strong>HTTP Live Streaming (HLS)</strong>—simple, flexible, and production-ready.</p>
<p>Whether you’re building a VOD platform, a live broadcasting pipeline, or a streaming backend for custom applications, HlsKit provides a robust toolkit that abstracts the complexities of video processing with <strong>FFmpeg</strong> and <strong>GStreamer</strong>, while offering developers full control and extensibility.</p>
<hr>
<h3>🎯 What is HlsKit?</h3>
<p>HlsKit is a <strong>high-level abstraction layer</strong> for video streaming pipelines, purpose-built in Rust. It supports HLS packaging, transcoding, resolution switching, encryption, and media introspection—all through a consistent and ergonomic API.</p>
<p>The library is structured around <strong>backend modularity</strong> and is evolving to support both <strong>CLI-based</strong> tools and <strong>native bindings</strong> for FFmpeg and GStreamer.</p>
<hr>
<h3>🧠 Core Philosophy</h3>
<ul>
<li>
<p>✅ <strong>High-level abstraction</strong> with strong Rust idioms.</p>
</li>
<li>
<p>🧩 <strong>Composable pipelines</strong> for flexible processing.</p>
</li>
<li>
<p>🔄 <strong>Multiple backends</strong> (FFmpeg, GStreamer—CLI and native).</p>
</li>
<li>
<p>⚙️ <strong>Feature flag–driven architecture</strong> for maximum control.</p>
</li>
<li>
<p>🔒 <strong>Secure and safe</strong> streaming with optional encryption support.</p>
</li>
<li>
<p>🚀 <strong>Performance-oriented</strong>, suitable for real-time workflows.</p>
</li>
</ul>
<hr>
<h3>🔧 Use Cases</h3>
<p>HlsKit is ideal for:</p>
<ul>
<li>
<p>Creating adaptive HLS streams from video files.</p>
</li>
<li>
<p>Building video processing pipelines (transcoding, resizing, fragmenting).</p>
</li>
<li>
<p>Integrating FFmpeg or GStreamer into Rust applications without boilerplate.</p>
</li>
<li>
<p>Embedding custom video logic in media servers, edge computing nodes, or serverless workers.</p>
</li>
</ul>
<hr>
<h3>🌐 Supported Features (as of v0.3.0)</h3>
<ul>
<li>
<p>HLS packaging (master + variants)</p>
</li>
<li>
<p>Multi-resolution encoding</p>
</li>
<li>
<p>AES-128 encryption support</p>
</li>
<li>
<p>CLI-based FFmpeg &amp; GStreamer support</p>
</li>
<li>
<p>Experimental <code inline="">zenpulse-api</code> (modern idiomatic API)</p>
</li>
<li>
<p>Modular design with backend switching</p>
</li>
<li>
<p>Graceful error handling and typed results</p>
</li>
</ul>
<hr>
<h3>🚧 Road to Native Bindings</h3>
<p>A major milestone for HlsKit is the integration of <strong>native FFmpeg and GStreamer bindings</strong>, available under the <code inline="">native-binding</code> feature. This eliminates shelling out to CLI tools and provides:</p>
<ul>
<li>
<p>Greater reliability</p>
</li>
<li>
<p>Better cross-platform support</p>
</li>
<li>
<p>Easier integration with other async Rust systems</p>
</li>
<li>
<p>Lower latency and better diagnostics</p>
</li>
</ul>
<p>Read more about the roadmap in the <a href="https://chatgpt.com/c/ROADMAP.md">📅 Roadmap page</a>.</p>
<hr>
<h3>🧪 API Evolution</h3>

API Style | Status | Feature Flag
-- | -- | --
Classic API | Supported, legacy | legacy-api
Zenpulse API | Modern, preferred | zenpulse-api


<p>All new features are now introduced under the Zenpulse API. The classic API will remain supported until <strong>v0.5.0</strong>, and will be removed in <strong>v0.6.0</strong>.</p>
<hr>
<h3>🛠 Getting Started</h3>
<p>Check the <a href="https://chatgpt.com/c/Installation.md">Installation Guide</a> to start using HlsKit in your project. You can also browse:</p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/Examples.md">API Examples</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/PipelineDesign.md">Pipeline Design</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Features.md">Feature Flags</a></p>
</li>
</ul>
<hr>
<h3>🙌 Contribute</h3>
<p>HlsKit is community-friendly and open to contributors. Whether you're fixing typos, improving documentation, or working on a new backend, your contributions are welcome!</p>
<p>Start with the <a href="https://chatgpt.com/c/Contributing.md">Contributing Guide</a> or open a <a href="https://github.com/your-org/HlsKit/discussions">Discussion</a>.</p>
<hr>
<h3>📬 Stay Updated</h3>
<p>Follow the project and its development by:</p>
<ul>
<li>
<p>Watching the GitHub repo</p>
</li>
<li>
<p>Checking the <a href="https://chatgpt.com/c/CHANGELOG.md">Changelog</a></p>
</li>
<li>
<p>Participating in discussions and issues</p>
</li>
</ul>
<hr>
<p>If you’d like, I can also help you generate the other pages mentioned above (<code inline="">Installation.md</code>, <code inline="">Examples.md</code>, etc.) to match the style. Would you like that?</p></body></html>Perfect. Here's a professional and informative **welcome document** for your GitHub Wiki page titled **"The HlsKit Handbook"**. This should serve as the landing page, clearly explaining what HlsKit is, what problems it solves, and what developers can expect from it.

---

## 📖 Welcome to The HlsKit Handbook

**HlsKit** is a modern, Rust-based library designed to make working with streaming media—particularly **HTTP Live Streaming (HLS)**—simple, flexible, and production-ready.

Whether you’re building a VOD platform, a live broadcasting pipeline, or a streaming backend for custom applications, HlsKit provides a robust toolkit that abstracts the complexities of video processing with **FFmpeg** and **GStreamer**, while offering developers full control and extensibility.

---

### 🎯 What is HlsKit?

HlsKit is a **high-level abstraction layer** for video streaming pipelines, purpose-built in Rust. It supports HLS packaging, transcoding, resolution switching, encryption, and media introspection—all through a consistent and ergonomic API.

The library is structured around **backend modularity** and is evolving to support both **CLI-based** tools and **native bindings** for FFmpeg and GStreamer.

---

### 🧠 Core Philosophy

* ✅ **High-level abstraction** with strong Rust idioms.
* 🧩 **Composable pipelines** for flexible processing.
* 🔄 **Multiple backends** (FFmpeg, GStreamer—CLI and native).
* ⚙️ **Feature flag–driven architecture** for maximum control.
* 🔒 **Secure and safe** streaming with optional encryption support.
* 🚀 **Performance-oriented**, suitable for real-time workflows.

---

### 🔧 Use Cases

HlsKit is ideal for:

* Creating adaptive HLS streams from video files.
* Building video processing pipelines (transcoding, resizing, fragmenting).
* Integrating FFmpeg or GStreamer into Rust applications without boilerplate.
* Embedding custom video logic in media servers, edge computing nodes, or serverless workers.

---

### 🌐 Supported Features (as of v0.3.0)

* HLS packaging (master + variants)
* Multi-resolution encoding
* AES-128 encryption support
* CLI-based FFmpeg & GStreamer support
* Experimental `zenpulse-api` (modern idiomatic API)
* Modular design with backend switching
* Graceful error handling and typed results

---

### 🚧 Road to Native Bindings

A major milestone for HlsKit is the integration of **native FFmpeg and GStreamer bindings**, available under the `native-binding` feature. This eliminates shelling out to CLI tools and provides:

* Greater reliability
* Better cross-platform support
* Easier integration with other async Rust systems
* Lower latency and better diagnostics

Read more about the roadmap in the [📅 Project Board & Roadmap](https://github.com/users/like-engels/projects/5/views/2)

---

### 🧪 API Evolution

| API Style    | Status            | Feature Flag   |
| ------------ | ----------------- | -------------- |
| Classic API  | Current, Supported, legacy | `legacy-api`   |
| Zenpulse API | Optional, Modern, preferred | `zenpulse-api` |

All new features are now introduced under the Zenpulse API. The classic API will remain supported until **v0.5.0**, and will be removed in **v0.6.0**.

---

### 🛠 Getting Started

Check the [[Installation Guide](https://chatgpt.com/c/Installation.md)](./Installation.md) to start using HlsKit in your project. You can also browse:

* [API Examples](https://github.com/like-engels/hlskit-rs/tree/main/example/src)]

---

### 🙌 Contribute

HlsKit is community-friendly and open to contributors. Whether you're fixing typos, improving documentation, or working on a new backend, your contributions are welcome!

Start with the [[Contributing Guide](https://chatgpt.com/c/Contributing.md)](./Contributing.md) or open a [[Discussion](https://github.com/your-org/HlsKit/discussions)](https://github.com/your-org/HlsKit/discussions).

---

### 📬 Stay Updated

Follow the project and its development by:

* Watching the GitHub repo
* Checking the [Changelog](https://github.com/like-engels/hlskit-rs/blob/main/CHANGELOG.md)
* Participating in discussions and issues