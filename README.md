# Downshift Parallel

A Windows app for downloading individual videos from YouTube, Facebook, TikTok and Instagram. Paste a batch of links, choose a quality for each video and run up to six downloads at once.

**[Open the executable on GitHub](./Downshift%20Parallel.exe)** and click **Download raw file**. Save it anywhere on your PC. Complete the setup below before the first download.

## What you need

The only file you need from this repository is `Downshift Parallel.exe`. The interface and download helper are built in. The app also uses the following software installed on your PC.

| Component | What the app uses it for |
| --- | --- |
| Windows 10 or 11, 64-bit, with [.NET Framework 4.8 or 4.8.1](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net481) | Runs the desktop interface. Most current Windows installations already include it. |
| [Python 3.12 for Windows](https://www.python.org/downloads/release/python-31210/) | Runs the download helper. This build looks for the current user's Python 3.12 installation. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) Python package | Reads video details and downloads streams. Installing only `yt-dlp.exe` will leave the Python module missing. |
| [FFmpeg](https://ffmpeg.org/download.html#build-windows) with `ffmpeg.exe` and `ffprobe.exe` | Checks media and joins separate video and audio streams. Both commands must be available. |
| [Node.js](https://nodejs.org/en/download) 22 or newer | Provides JavaScript support for YouTube. Node.js 24 was tested. |
| [Pillow](https://pypi.org/project/pillow/) (optional) | Displays some thumbnail formats. |

## Set up a Windows PC

1. Install **Python 3.12** using the **Windows installer (64-bit)** linked above. Choose the default per-user installation with pip. The app expects `%LOCALAPPDATA%\Programs\Python\Python312\python.exe`.
2. Open PowerShell as your normal user. Install the Python packages and any missing tools.

   ~~~powershell
   $python = "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe"
   & $python -I -m pip install --upgrade "yt-dlp[default]" Pillow
   winget install --id Gyan.FFmpeg --exact
   winget install --id OpenJS.NodeJS.LTS --exact
   ~~~

   If you don't have WinGet, use the FFmpeg and Node.js links above. For a manual FFmpeg install, add the folder containing both executables to your user `Path`.

3. Close and reopen PowerShell. Check that the same Python interpreter the app uses can find everything.

   ~~~powershell
   $python = "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe"
   & $python -I -c "import yt_dlp.version, shutil; print('yt-dlp', yt_dlp.version.__version__); print({tool: bool(shutil.which(tool)) for tool in ('ffmpeg','ffprobe','node')})"
   node --version
   ~~~

   You should see a yt-dlp version, three `True` values and a Node.js version of at least 22. Reopen Downshift after installing or updating dependencies.

## Download videos

1. Double-click **Downshift Parallel.exe**.
2. Copy one or more video links, preferably one per line. Click **Paste** to add them directly, or paste into the field and click **Add links**.
3. Wait for the previews. Choose a quality in each row. The first available option is selected by default.
4. Choose a folder under **Save to**. The default is your Windows Downloads folder.
5. Set **Parallel downloads** from 1 to 6. The default is 3. Click **Download all** or **Download** on one row.

Add more videos while other downloads run. **Cancel**, **Resume** and **Retry** affect only their own row. **Show file** opens the saved file in Explorer. **Clear completed** removes finished rows and leaves files on disk.

## Troubleshooting

- **The app opens but previews fail.** Check the Python path and run the version checks above. Python packages installed only in another interpreter or a virtual environment are unavailable to this build.
- **A site stopped working.** Rerun the pip command to update yt-dlp and its companion packages. For a short share link, try the full video URL from your browser.
- **A video is unavailable.** Use an individual public video that opens while signed out. Private posts, sign-in prompts, live streams and multi-video posts can prevent downloads. Use only content you have permission to download.
- **Files end in .mkv.** When video and audio arrive separately, FFmpeg combines them in an MKV container without re-encoding. Single-file downloads retain their source container.
- **A transfer stopped.** Retry the same video at the same quality in the same folder. Partial files can resume when the server supports it. Closing the app stops active transfers and clears the in-memory queue.

## Verify the executable

Run this command in the folder containing the downloaded file.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Downshift Parallel.exe"
~~~

Expected SHA-256 for this build

~~~text
26F98E11A5EE32D529033A3C7970DB964AE0970D699920D84968B0EFCD8F4F07
~~~
