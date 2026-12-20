# LocalBRoll — Offline AI Video Culling & Instant Local Footage Search (macOS Apple Silicon)

**100% Local Offline · Zero Cloud Uploads · One-Time Purchase**

LocalBRoll helps wedding videographers, documentary shooters, and video creators cull hours of raw `.MOV`/`.MP4` footage in minutes and search any shot in 30 milliseconds across local folders and unplugged external SSDs.

## Key Capabilities

- **Automated Technical Video Culling**: Real native Swift computer vision (4-neighbor Laplacian variance sharpness, frame-to-frame motion/jerk camera stability, and luminance/clipping exposure analysis) flags blurry, shaky, underexposed, and overexposed shots automatically.
- **Fast Keyboard Triage**: Review footage with `P` (Keep), `X` (Reject), `U` (Unmark), `Space` (Play/Pause), and `← / →` (Previous/Next), plus 1-click **Auto-Reject Flagged**.
- **Duplicate / Burst Take Grouping**: Clusters visually similar takes using Clipstral 1024-dim embeddings and highlights the sharpest, steadiest best take with 1-click **Keep Best & Reject Others**.
- **30ms Offline Tri-Modal Search**: Search by visual scene (`Clipstral 1B 5-bit MLX`), spoken dialogue (`Silero VAD v5` + `Cohere Transcribe 2.0 Nano 8-bit MLX`), on-screen text (`Apple Vision OCR`), or reference image — even across disconnected external drives.
- **Optional Open-World Scene Naming**: Local `Qwen3.5-0.8B-4bit` MLX vision-language engine generates natural titles and searchable tags asynchronously without blocking indexing.
- **One-Click Selects Export**: Export your picked clips cleanly into a `Selects/` folder (lossless trimmed subclips or original files) ready for Premiere Pro, Final Cut Pro, DaVinci Resolve, or CapCut.

## Architecture

- `apps/desktop`: Tauri v2 + React + TypeScript native macOS desktop app (`English` default, full `中文` toggle).
- `native/macos-bridge`: Swift `AVFoundation` + `VideoToolbox` + `CoreImage` + `Vision` media & quality pipeline.
- `native/macos-appkit-bridge`: Native macOS AppKit drag-out, clipboard, and folder picker bridge.
- `services/mlx-worker`: Apple Silicon MLX inference sidecar with single-model unified memory isolation and resumable model downloads.
- `crates/core-*`: Rust workspace (`core-db`, `core-ipc`, `core-indexer`, `core-search`, `core-export`, `core-cli`).
- `apps/web`: Marketing landing page & Vercel Serverless API routes for Creem.io checkout and license activation/validation/deactivation.

## Pricing & Licensing

- **Free Trial**: Full features up to 100 indexed clips (no credit card required).
- **Pro Lifetime ($49 one-time via Creem)**: Unlimited clips, unlimited folders/drives, and unlimited Selects exports.
