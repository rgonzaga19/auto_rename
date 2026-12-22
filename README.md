# PDF Auto Rename

This folder is a standalone static web app. Upload the entire folder to any static web host and serve `index.html` at its root. No Python server or API is required.

The browser handles PDF grouping, preview, ZIP/RAR extraction, and ZIP creation. Selected PDFs are processed locally in the browser. ZIP/RAR extraction uses the bundled libarchive WASM files; keep the `vendor` directory alongside the app files when deploying.

For local use, serve this folder over HTTP (for example, with `python -m http.server` from this folder) and open the shown local address. The archive worker requires a modern browser with ES module workers and WebAssembly support.

Third-party licenses are included beside the bundled library in `vendor/libarchive/LICENSE`.
