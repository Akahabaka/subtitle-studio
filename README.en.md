# 字幕工坊 · Subtitle Studio

![Subtitle Studio: lossless remuxing, soft subtitle muxing, high-quality burn-in](docs/images/cover-github.png)

[简体中文](README.md) | [English](README.en.md) | [日本語](README.ja.md)

A desktop tool with a Chinese interface for remuxing videos and working with subtitles on Windows 11 x64. All media processing happens locally. Configure individual videos or process multiple videos in a sequential queue.
~~Here to help clip translators and video creators! Thank you, ChatGPT!~~

> The current stable release is 1.1.0. The main processing workflows and dedicated subtitle burn-in tests have passed. Testing on a clean Windows 11 installation and under actual disk exhaustion remains incomplete. Preview a frame and generate a 10-second sample before a full burn-in.

![High-quality burn-in: tracks, external subtitles, frame preview, and burn-in settings](docs/images/burn.png)

<table><tr>
<td><img src="docs/images/remux.png" alt="Lossless remuxing: track compatibility and output format"></td>
<td><img src="docs/images/queue.png" alt="Processing queue: three jobs completed in order"></td>
</tr><tr><td align="center">Lossless remuxing</td><td align="center">Batch queue</td></tr></table>

## Three modes

| Mode | Output | Processing |
|---|---|---|
| Lossless remuxing | MKV / MP4 | Copies selected video and audio streams without re-encoding |
| Soft subtitle muxing | MKV | Multiple ASS / SRT files, track names, languages, default track, and TTF / OTF font attachments |
| High-quality subtitle burn-in | MP4 | Renders with libass; H.264 CRF 18 / slow; copies AAC audio and converts other audio codecs to AAC |

Includes track compatibility checks, subtitle font and attachment checks, UTF-8 / UTF-16 / GB18030 support, frame previews, 10-second samples, progress reporting, cancellation, and logs. Outputs are saved as new files with automatic numbering for name conflicts. Temporary outputs are checked before being promoted to final files.

## Usage

Fully extract the Windows package, including the runtime and `engines` folder, then run `SubtitleStudio.exe`. No development environment is required. The source repository does not include the processing engines or runtime.

The application interface is currently in Chinese. Chinese button labels below help you locate the corresponding controls; this README translation does not change the interface language.

1. Drag in an MKV / MP4 file and select a mode.
2. Select the tracks to keep, then add subtitles and fonts. For burn-in, select one subtitle and one audio track.
3. Check the subtitle text and fonts, and choose an output folder.
4. For burn-in, preview a frame and create a short sample before starting the full job.

Edit the output base name beside the output folder, or click **浏览…** (Browse) to set both. The default is `original_name_output`, with automatic numbering for conflicts. Individually configured queue jobs keep their custom names. Batch import uses each video’s original name. The external subtitle and font panel appears in the muxing and burn-in modes.

See the [user guide](docs/使用说明.md) and [acceptance test report](docs/验收报告.md), both currently in Chinese.

### Remembered settings and batch processing

The mode, output format, output folder, and SRT style are saved to `%LOCALAPPDATA%/SubtitleStudio/settings.json` and restored on startup. Source files, track selections, and the queue are not saved.

- **One at a time**: configure a video, then click **加入队列** (Add to queue) at the bottom. Each job keeps its own settings.
- **Batch import**: on the **处理队列** (Queue) page, click **批量选择视频…** (Select multiple videos) or drag in several videos. ASS/SRT files with the same base name in the same folder are matched automatically.
- **Run**: click **开始队列 / 重试未完成** (Start queue / Retry unfinished). A failed job does not stop the rest; retry skips completed jobs.

Matching rules, encoding detection, and caveats are described in the [user guide](docs/使用说明.md#设置记忆和批量处理) (Chinese).

### Processing limits

- **Remuxing preserves encoded video and audio data.** Containers, headers, and timeline origins may change. AAC priming and end trimming may be interpreted differently by containers and players; whole-file hashes cannot establish audio/video quality equivalence.
- **Use MKV to mux ASS/SRT without converting them.** MP4 cannot preserve these subtitles and font attachments as-is. Deselect incompatible tracks or switch to MKV. MP4 `mov_text` subtitles are not silently converted when remuxing to MKV either.
- **Burn-in re-encodes the video.** Subtitles become part of the image. Source resolution and frame timing are preserved. HDR, HLG, and Dolby Vision inputs show a warning before previews, samples, and burn-in. Confirm to continue. H.264 8-bit output may lose HDR information, dynamic metadata, and color precision, and brightness or colors may change. HDR-to-SDR tone mapping is currently unavailable. Batch jobs use one confirmation, with a new warning on retry.
- ASS playback depends on the player's support for styles and fonts. A font installed on the computer is not necessarily attached to the MKV file.
- The batch queue processes local videos one at a time. A subtitle editor and automatic Bilibili uploads are not included.

## Build from source

Requires Windows x64 and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```powershell
dotnet build SubtitleStudio/SubtitleStudio.csproj -c Release
dotnet publish SubtitleStudio/SubtitleStudio.csproj -c Release -r win-x64 --self-contained true -o publish
```

Place these programs in `publish/engines/`:

| Files | Tested version | Source |
|---|---|---|
| ffmpeg.exe / ffprobe.exe | FFmpeg 9.0.2 essentials, including libass / libx264 | [Gyan Windows builds](https://www.gyan.dev/ffmpeg/builds/) |
| mkvmerge.exe / mkvextract.exe | MKVToolNix 103.0 x64 | [MKVToolNix](https://mkvtoolnix.download/downloads.html) |

Keep component licenses and version information. See [third-party components](docs/第三方组件.txt) (Chinese). Processes are launched using `ProcessStartInfo.ArgumentList`; paths are not passed through a shell.

GitHub Actions checks Windows builds and self-contained publishing. It does not constitute full media acceptance testing.

## Development and testing

- [agent.md](agent.md): project conventions, module responsibilities, validation requirements, and release checks (Chinese).
- [tests/README.md](tests/README.md): generating fixtures and running integration tests (Chinese).
- `MediaEngine.cs`: engine processes, media probing, compatibility, and text encoding.
- `JobRunner.cs`: job validation, remuxing, muxing, burn-in, previews, and output validation.
- `SubtitleInspector.cs`: subtitle text, ASS font references, and MKV font attachments.
- `MainWindow.xaml` / `.cs`: WPF interface and interaction.

Tests use locally generated color bars, black video, and sine-wave audio. They cover encoded stream copying, VFR, nonzero start times, ASS/SRT, preview consistency, default audio tracks, fonts, text encoding, cancellation, and damaged input. System fonts are used only for local testing and are not committed to the repository.

When reporting an issue, include reproduction steps, the processing mode, source track details, and error logs. Logs contain local paths; remove personal information before sharing them. Do not publicly upload videos or fonts without authorization.

## License

Application source code is licensed under [MIT](LICENSE). FFmpeg, MKVToolNix, .NET, fonts, and other third-party components retain their own licenses; MIT does not cover them. The repository does not include third-party binaries or system fonts.
