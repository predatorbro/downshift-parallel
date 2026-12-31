# Downshift Parallel

A Windows app for downloading videos from YouTube, Facebook, TikTok, Instagram, Pinterest and X (Twitter). Mix YouTube MP3 audio and regular videos in one queue, with up to six downloads at once.

**[Open the executable on GitHub](./Downshift%20Parallel.exe)** and click **Download raw file**. Save it anywhere on your PC. Complete the setup below before the first download.

## What you need

The only file you need from this repository is `Downshift Parallel.exe`. The interface and download helper are built in. The app also uses the following software installed on your PC.

| Component | What the app uses it for |
| --- | --- |
| Windows 10 or 11, 64-bit, with [.NET Framework 4.8 or 4.8.1](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net481) | Runs the desktop interface. Most current Windows installations already include it. |
| [Python 3.12 for Windows](https://www.python.org/downloads/release/python-31210/) | Runs the download helper. This build looks for the current user's Python 3.12 installation. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) Python package | Reads video details and downloads streams. Installing only `yt-dlp.exe` will leave the Python module missing. |
| [FFmpeg](https://ffmpeg.org/download.html#build-windows) with `ffmpeg.exe` and `ffprobe.exe` | Checks media, merges separate streams and converts YouTube audio to MP3. Both commands must be available. |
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
3. Wait for the previews. Choose a resolution in each row, or select **MP3 audio** for a YouTube link. The first available video quality is selected by default.
4. Choose a folder under **Save to**. The default is your Windows Downloads folder.
5. Set **Parallel downloads** from 1 to 6. The default is 3. Click **Download all** or **Download** on one row.

Add more videos while other downloads run. **Cancel**, **Resume** and **Retry** affect only their own row. **Show file** opens the saved file in Explorer. **Clear completed** removes finished rows and leaves files on disk.

## YouTube audio only

Paste a YouTube video or Shorts link. Once the row says **Ready**, open its resolution dropdown, scroll to **MP3 audio** and click **Download**. Downshift prefers an audio-only stream and uses FFmpeg to save a single MP3. If only a combined stream is available, it extracts the audio from that stream. MP3 conversion is lossy. The option appears only when the video has a usable audio track.

## Pinterest and X

- **Pinterest** supports individual video Pins. Copy the Pin link, not the board address. Photo-only Pins have no video to download.
- **X** supports public video posts from both x.com and twitter.com. For a post with several videos, open the individual video and copy its link, including the video number when present.
- Short links from pin.it and t.co must lead to a supported post on the same platform. If the link fails, open the post in a browser and copy the full address.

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
DF34FDEBB08676A82ABD8893FD7C0F350DED48C39D2453D2DDE831F9CE727436
~~~
