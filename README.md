<h1 align="center">Loom Desktop Business - Asynchronous Video Messaging Client on Windows 10/11</h1>

<p align="center"><i>Loom Desktop Business is the Windows client for recording screen and camera video, then distributing it to team workspaces with timestamped comments and viewer analytics. This page documents deployment requirements, local configuration paths, shortcut and CLI reference, and known Windows issues for IT administrators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ffa500?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Loom Desktop Business on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://mittal-donna.github.io/loom-desktop-business/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#capture-mode-comparison">Capture Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Loom Desktop Business installs as a per-user Windows application that captures display, webcam, and microphone input, then uploads the encoded result to a team library. Sharing is link-based, and playback is browser-independent, so a recipient does not need the desktop client to watch or comment.

### What It Does

Records a chosen display, window, or region alongside camera and mic tracks, then produces a shareable link with viewer-level analytics. Comments are anchored to a video timestamp so reviewers can reply at the exact frame in question rather than in a separate thread.

### Who It Is For

Support and engineering teams that file walkthrough recordings, product teams circulating demo clips, and trainers producing short async explainers. The Business tier adds team workspaces, admin-managed policies, and per-viewer engagement reporting.

### What Ships in the Build

The installer package delivers the main recorder executable, a background capture helper that starts with the user session, a tray controller, and a headless CLI binary used for scripted recording and enrollment. Group Policy ADMX templates are included separately for managed fleets.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 2 cores at 2.0 GHz | 4 cores at 2.8 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or display | 1280x720 display, WDDM 1.3 driver | 1920x1080 display, hardware H.264 encoder |
| Storage | 500 MB free | 2 GB free on the volume holding the recording cache |
| Network | 5 Mbps upload | 15 Mbps upload for 1080p capture |

## Key Features

* **Multi-source capture** , records display, window, region, camera, and system audio in a single take.
* **Timestamped comments** , attaches threaded replies to a specific second in the video timeline.
* **Viewer insights** , reports per-viewer watch duration, completion rate, and reaction counts.
* **Team workspaces** , scopes recordings, folders, and permissions to a shared team library.
* **Background recorder** , keeps a tray-resident capture helper available without the main window open.
* **Admin policy support** , applies ADMX-backed settings for storage, upload, and camera defaults.
* **Link permissions** , restricts playback to workspace members or opens it to anyone with the URL.
* **Local cache control** , caps the on-disk recording spool and clears it after successful upload.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Loom\Desktop\config.json` | Per-user client settings written by the tray app |
| `%LOCALAPPDATA%\Loom\Desktop\logs` | Rotating diagnostic logs for recorder and uploader |
| `%LOCALAPPDATA%\Loom\Desktop\spool` | Temporary recording cache before upload completes |
| `%APPDATA%\Loom\Desktop\session` | Sign-in token and workspace membership cache |
| `%PROGRAMDATA%\Loom\Desktop\policies` | Machine-wide policy values applied from ADMX templates |
| `%PROGRAMDATA%\Loom\Desktop\updates` | Staged installer payloads for the update channel |

| Setting | Default | Notes |
|---|---|---|
| `StartWithWindows` | `true` | Launches the tray helper at user sign-in |
| `UpdateChannel` | `stable` | Accepts `stable` or `beta`; beta gates new codecs |
| `RecordHotkey` | `Ctrl+Shift+L` | Global start/stop capture binding |
| `CameraDefault` | `off` | Camera source enabled per recording when set to `on` |
| `LogLevel` | `info` | Raise to `debug` only while filing a support case |
| `TelemetryLevel` | `basic` | Set to `off` to disable usage counters |
| `SpoolCapMB` | `2048` | Maximum local recording cache before oldest clips purge |

## Capture Mode Comparison

| Mode | Typical CPU use | Output | Audio sources | When to pick |
|---|---|---|---|---|
| Screen and camera | 18 to 28% | 1080p MP4 | Mic and system | Walkthroughs where the presenter's face matters |
| Screen only | 8 to 14% | 1080p MP4 | Mic and system | Demos, bug repros, long recordings |
| Camera only | 5 to 9% | 720p MP4 | Mic only | Quick status updates and standups |
| Region capture | 6 to 12% | 1080p MP4 | Mic and system | Focused UI steps without exposing the full desktop |
| Scripted CLI take | 10 to 20% | 1080p MP4 | Mic and system | Repeatable recordings in automation pipelines |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Start or stop recording | `Ctrl+Shift+L` |
| Cancel the current recording | `Esc` while the countdown runs |
| Open the recording control panel | `Ctrl+Shift+P` |
| Toggle camera during recording | `Ctrl+Shift+C` |
| Mute or unmute the microphone | `Ctrl+Shift+M` |
| Pause and resume capture | `Ctrl+Shift+Space` |
| Copy the last share link | `Ctrl+Shift+U` |
| Open the Loom library in the browser | `Ctrl+Shift+O` |
| Show or hide the tray menu | `Win+B`, then arrow to the Loom icon |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--record` | `screen` \| `camera` \| `region` | Starts a capture with the given mode and exits after upload |
| `--output` | `<path>` | Writes the finished MP4 to a local path instead of uploading |
| `--duration` | `<seconds>` | Hard-stops the capture after the given interval |
| `--workspace` | `<id>` | Targets a specific team workspace for the resulting video |
| `--upload` | `on` \| `off` | Overrides the default upload-after-record behavior |
| `--config` | `<path>` | Loads an alternate `config.json` for the run |
| `--log-level` | `info` \| `debug` \| `warn` | Sets verbosity for the invocation |
| `--enroll` | `<token>` | Registers the machine into a managed workspace using an admin token |

```bash
LoomDesktop.exe --record screen --duration 120 --workspace team-42 --upload on
```

| Exit Code | Meaning |
|---|---|
| `0` | Recording finished and upload succeeded |
| `2` | Capture aborted by the user or hotkey |
| `5` | Upload failed, recording retained in the local spool |
| `7` | Invalid workspace or expired enrollment token |
| `9` | Output path unwritable or spool volume full |

## Troubleshooting

### Recording starts but produces a black frame

Common when the target window uses hardware overlay or a protected surface that the desktop compositor cannot capture.

1. Close and relaunch the target application after starting the Loom tray helper.
2. Switch the capture mode from window to full display, then retry.
3. Disable hardware acceleration inside the application being recorded.
4. Check that `%LOCALAPPDATA%\Loom\Desktop\logs` shows a capture surface warning at `debug` level.

### Camera preview shows but the camera track is missing from the upload

The camera source can detach when another application claims the device mid-recording.

1. Close other apps that hold the camera (Teams, Zoom, OBS) before recording.
2. Confirm the correct device is selected under the camera default setting.
3. Re-run a short 15-second test capture with `--log-level debug`.
4. If the device is a virtual camera driver, update the driver vendor package.

### Upload stalls at a fixed percentage

Usually a proxy or TLS inspection appliance breaking the resumable upload channel.

1. Verify `%APPDATA%\Loom\Desktop\session` is writable and the token has not expired.
2. Add the upload endpoint to the proxy allowlist used by your network team.
3. Toggle `UpdateChannel` to `stable` in case a beta build regressed uploads.
4. Clear `%LOCALAPPDATA%\Loom\Desktop\spool` only after confirming the failed clip is not needed.

### Hotkey does nothing when a full-screen game or app is focused

Global hotkeys registered by the tray helper can be swallowed by exclusive full-screen applications.

1. Exit full-screen mode in the foreground app before pressing the shortcut.
2. Open the tray menu and use the on-screen start control as an alternative.
3. Rebind `RecordHotkey` to a less contested combination in `config.json`.
4. Restart the tray helper so the new binding registers.

## FAQ

### Does the desktop client need to stay signed in for shared links to play?

No. Playback is served from the workspace web front end, so a recipient opens the link in any browser. The recorder machine only needs an active session to upload new recordings and to refresh workspace membership.

### Can an administrator lock the recording output to a local folder?

Yes. Setting `--upload off` along with `--output <path>` in a managed shortcut or scheduled task forces local-only capture. Combine it with a machine policy under `%PROGRAMDATA%\Loom\Desktop\policies` to keep the default upload behavior off across the fleet.

### Why does the installer request camera and microphone permissions on first launch?

Windows 10 and 11 gate device access through per-app privacy settings. The recorder must appear under Settings > Privacy > Camera and Settings > Privacy > Microphone for capture to work, and a managed device can pre-approve these through Group Policy.

## Notes

Loom is a trademark of Loom, Inc. This page documents the Windows desktop client and its local configuration surfaces for administrative reference; product behavior, feature availability, and system requirements are set by the vendor and can change between releases.