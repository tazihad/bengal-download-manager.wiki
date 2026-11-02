# Troubleshooting

## App will not start

Make sure you have Python 3.10 or newer and the Qt6 libraries installed. Try running from a terminal to see the error message:

```bash
python src/main.py
```

For more details, run with debug mode:

```bash
python src/main.py --debug
```

## Download does not start

- Check that the link is a direct file link, not a web page.
- Make sure you are connected to the internet.
- Try pausing and resuming the download.
- If the server does not support splitting files, the app uses one connection automatically.

## Download is slow

- Some servers limit the speed per connection. The app splits files into parts to get more speed.
- Check if you set a speed limit in **Options**. Turn it off or raise it.
- Try the Aria2 engine if you are using the built-in downloader.

## Browser extension does not work

- Make sure Bengal Download Manager is running.
- Make sure the extension is installed and enabled in your browser.
- Refresh the browser page and try clicking the download link again.

## App is already running

Bengal Download Manager only allows one copy at a time. Close the other window first, or use `--no-single-instance` to run a second copy.

## Still having problems?

Check the [Latest Release](https://github.com/tazihad/bengal-download-manager/releases/latest) page or open an issue on GitHub.
