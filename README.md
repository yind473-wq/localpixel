# LocalPixel · 像素工坊

**Private, offline, batch image tools.** 免费、离线、本地批量图片工具。

Open `index.html` directly in a modern browser. No installation, account, external library, network request or API key is required.

## Features / 功能

- Convert browser-decodable images to WebP, JPEG or PNG.
- Adjust JPEG/WebP quality and maximum image dimensions without upscaling.
- Download individual results or a ZIP of successful files; duplicate output names are resolved.
- Process files locally. Canvas re-encoding does not copy original EXIF/GPS metadata.
- Show file sizes, aggregate size change and per-file errors.

## Run locally / 本地运行

Double-click `index.html`, or serve the folder:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Create an empty public repository named `localpixel` (or any available name).
2. Upload `index.html`, `README.md`, and `LICENSE` to the repository root on `main`.
3. In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`.
4. The Pages link will appear after a successful deployment.

## Limitations / 边界

- HEIC, AVIF and other source formats depend on browser decoders. Animated images become static.
- JPEG transparency is composited on white. PNG encoding is lossless, not necessarily smaller than the original. Resizing and conversion can alter image appearance.
- The app does not make network requests. Hosting providers can still log page requests. Re-encoding does not remove identifying visual content or guarantee all metadata is absent.
- Per batch: 200 files, 500 MiB input; per decoded image: 50 million pixels and 16,384 px maximum side. Browser/device limits may be lower. ZIP export uses uncompressed ZIP32 entries and consumes memory.
- The initial version is a standalone HTML implementation. No backend or telemetry.

## License

MIT. See `LICENSE`.
