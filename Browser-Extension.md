# Browser Extension

The browser extension lets Bengal Download Manager catch download links from Firefox, Chrome, Edge, and Brave. When you click a download link in your browser, the link is sent to the app automatically.

## Install the extension

- **Firefox:** Get the add-on from the [Firefox Add-ons Store](https://addons.mozilla.org/en-US/firefox/addon/bengal-dm-integration-module).
- **Chrome / Chromium / Edge / Brave:** Install the full-featured extension offline package from the [Latest Release](https://github.com/tazihad/bengal-download-manager/releases/latest).

## How to use

1. Make sure Bengal Download Manager is running.
2. Install the browser extension.
3. Click a download link on any website.
4. The link opens in Bengal Download Manager and the download starts.

The app listens on a local port on your computer. Only your browser can talk to it.

## Chrome Web Store & Google policies

The Chrome Web Store version is a lightweight integration module that sends media page URLs to Bengal Download Manager, which extracts and muxes streams locally using yt-dlp and FFmpeg. Because Chrome Web Store policies restrict extensions that bundle or ship download-backend binaries, the full-featured extension (with direct stream capture, Aria2 integration, and all media backends enabled) is distributed as an offline package from the GitHub releases page instead.

To install on Chrome, Chromium, Edge, or Brave:

1. Download the Chrome/Chromium `.zip` or `.crx` package from the [Latest Release](https://github.com/tazihad/bengal-download-manager/releases/latest).
2. Extract the ZIP (or load the CRX) and enable **Developer mode** in `chrome://extensions`.
3. Click **Load unpacked** and select the extracted folder, or drag the CRX into the extensions page to install.
4. Make sure Bengal Download Manager is running and configured on the same IPC port shown in the extension options.
