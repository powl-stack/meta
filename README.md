# Meta Stream Hub

A compact web app designed for Meta Ray-Ban Display and small-screen browsers.

## Features
- Large, gesture-friendly shortcuts for Netflix, Prime Video, YouTube, Disney+, Hulu, Max, Apple TV+, and Paramount+.
- Native HTTPS links for reliable same-tab launch, with optional new-tab targets.
- Local MP4/video playback.
- Playback from a direct HTTPS MP4 URL.
- Optional in-browser conversion of personal video files to H.264/AAC MP4 using FFmpeg.wasm.
- Installable PWA shell and offline app interface.

## Important limitation
The app does not download, capture, decrypt, or convert protected streaming-service video. Major commercial services use DRM and their playback/authentication behavior depends on the glasses browser and each provider's policies.

## Hosting
Upload all files to any static HTTPS host, such as GitHub Pages, Cloudflare Pages, Netlify, or Vercel. HTTPS is required for the service worker and is recommended for media playback.

## Local test
Run a local web server rather than opening index.html directly:

    python3 -m http.server 8080

Then open http://localhost:8080/meta-stream-hub/

## Best MP4 format
- Container: MP4
- Video: H.264/AVC
- Audio: AAC
- Web optimized: fast-start metadata


## Streaming-service launch behavior

The app uses ordinary native HTTPS anchor links for Netflix, Prime Video, YouTube, YouTube TV, and other services. This avoids scripted redirects, iframe restrictions, and popup-dependent launch logic. Same-tab navigation is the default; optional new-tab targets can be enabled. Actual video playback still depends on the service supporting the device browser, DRM, codecs, account region, and login state.
