# VantaCut
[README.md](https://github.com/user-attachments/files/35522831/README.md)
A l# VantaCut

A lightweight Windows desktop video editor starter built with **C# and WPF**. It has no NuGet package dependencies.

## What works

- Import common video formats into the media library.
- Preview video in the editor.
- Add media to a horizontal timeline, reorder clips, and remove clips.
- Set In/Out points in seconds or set them from the preview playhead.
- Split a clip at the current playhead position.
- Play through the timeline in clip order.
- Save and reopen `.vcut` project files. Project files store source paths and edit points; the original media files are not modified.
- Export an MP4 through FFmpeg when `ffmpeg.exe` is available on `PATH` or beside `VantaCut.exe`.

## Requirements

- Windows 10/11, 64-bit.
- .NET 10 SDK to build the project.
- FFmpeg is optional for editing and project files, but required for MP4 rendering.

## Run it

Open PowerShell in the `VantaCut` folder and run:

```powershell
dotnet run
```

To build a Windows executable:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true /p:PublishSingleFile=true
```

The published app will be under:

```text
bin\Release\net10.0-windows\win-x64\publish\
```

## Export note

VantaCut renders clips as 1920x1080, 30 FPS H.264 MP4 segments and joins them. For the most reliable result, use clips with compatible audio tracks. FFmpeg is not bundled with this source project.
ightweight Windows desktop video editor starter built with **C# and WPF**. It has no NuGet package dependencies.

## What works

- Import common video formats into the media library.
- Preview video in the editor.
- Add media to a horizontal timeline, reorder clips, and remove clips.
- Set In/Out points in seconds or set them from the preview playhead.
- Split a clip at the current playhead position.
- Play through the timeline in clip order.
- Save and reopen `.vcut` project files. Project files store source paths and edit points; the original media files are not modified.
- Export an MP4 through FFmpeg when `ffmpeg.exe` is available on `PATH` or beside `VantaCut.exe`.

## Requirements

- Windows 10/11, 64-bit.
- .NET 10 SDK to build the project.
- FFmpeg is optional for editing and project files, but required for MP4 rendering.

## Run it

Open PowerShell in the `VantaCut` folder and run:

```powershell
dotnet run
```

To build a Windows executable:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true /p:PublishSingleFile=true
```

The published app will be under:

```text
bin\Release\net10.0-windows\win-x64\publish\
```

## Export note

VantaCut renders clips as 1920x1080, 30 FPS H.264 MP4 segments and joins them. For the most reliable result, use clips with compatible audio tracks. FFmpeg is not bundled with this source project.
