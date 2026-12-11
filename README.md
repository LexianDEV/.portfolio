<!-- Nuance Section -->
<div style="display: flex; gap: 10px; justify-content: center; margin-bottom: 1em;">
    <img src="https://raw.githubusercontent.com/LexianDEV/.portfolio/master/img/nuance1.jpg" alt="Nuance Portfolio Image 1" style="width: 30%;">
    <img src="https://raw.githubusercontent.com/LexianDEV/.portfolio/master/img/nuance2.jpg" alt="Nuance Portfolio Image 2" style="width: 30%;">
    <img src="https://raw.githubusercontent.com/LexianDEV/.portfolio/master/img/nuance3.jpg" alt="Nuance Portfolio Image 3" style="width: 30%;">
</div>

## Nuance

Nuance is a content management system dedicated to distributing software updates and application content data.

**GitHub coming soon!**

<hr>

<!-- GoExport Section -->
<div style="display: flex; justify-content: center; margin-bottom: 10px;">
    <img src="https://raw.githubusercontent.com/LexianDEV/.portfolio/master/img/goexport2-website.png" alt="The GoExport website" style="width: 91%;">
</div>
<div style="display: flex; gap: 10px; justify-content: center; align-items: flex-start; margin-bottom: 1em;">
    <img src="https://raw.githubusercontent.com/LexianDEV/.portfolio/master/img/goexport2-main.png" alt="GoExport 2 GUI main window" style="width: 45%;">
    <img src="https://raw.githubusercontent.com/LexianDEV/.portfolio/master/img/goexport2-advanced.png" alt="GoExport 2 GUI advanced settings" style="width: 45%;">
</div>

## GoExport

GoExport exports **GoAnimate** and **Wrapper: Offline** movies to video. It plays each movie in a Flash-enabled Chromium browser and records it.

**GoExport 2 is coming soon** and is currently in testing. It's a full rework: it's portable (extract it anywhere and run it, with no installer or administrator rights), runs on both **Windows and Linux**, and exports to MP4, MOV or MKV.

A GoExport 2 release will contain two programs:

- **GoExport**, the command-line tool that does all the work.
- **GoExport-GUI**, a desktop app with presets (such as FlashThemes), a video ID browser and an Advanced panel that exposes every recording option.

### What's coming in 2.x

- **New commands:** `record` exports a movie by recording its playback, and an alpha `export` command renders frame by frame, rebuilding the audio from the movie's XML.
- **`doctor` command** to check whether a computer is ready to export.
- **Automatic dependencies:** GoExport checks its bundled Chromium, ChromeDriver, Pepper Flash and FFmpeg before each export and offers to repair anything missing.
- **Recording backends:** the built-in CaptureKit backend (application or system audio, with hardware H.264 encoding through NVENC, QSV or AMF when available) or OBS.
- **Browser verification:** when a site shows a Cloudflare or Anubis check, GoExport pauses so you can complete it in its own browser, then resumes the export automatically.
- **`goexport://` links:** an optional per-user URL protocol lets other apps start a recording, which you confirm before it runs.
- **Automation-friendly:** `--json` outputs progress, completion and errors as JSON Lines for scripts and integrations.

[Check out the website](https://goexport.lexian.dev/), [GitHub](https://github.com/GoExport/GoExport) (the [2.x branch](https://github.com/GoExport/GoExport/tree/2.x) has the work in progress) and the [Wiki](https://github.com/GoExport/GoExport/wiki)
