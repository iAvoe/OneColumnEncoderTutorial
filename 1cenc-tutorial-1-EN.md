# 1cenc Basic Workflow Tutorial

This document is aimed at beginners, explaining the workflow from download to encoding. Please note that screenshots are taken in the past and may not reflect the current UI.

## Download and "Installation"

1cenc requires Windows 10 version 1607 minimum; version 1809 / 21H2 (LTSC) or higher is recommended
- 64-bit OS: download `1cenc-win-x64.7z`
- 32-bit OS: download `1cenc-win-x86.7z`
- The 32-bit version is not recommended for general use

> Some bundled tools lack 32-bit support, resulting in limited functionality.

### Download and "Installation" — Extracted File List

<img src="./img-all/1-Extract-Archive.png" alt="Extracted file list" width=300 />

- `1cenc` folder: bundled tools, queue list data, encoding runtime logs, settings, and other data
- `OneColumnEncoder.exe`: main program
- `OneColumnEncoder.pdb`: debug information (upload when reporting issues)
- `x64-upstreams-encoders.7z`: archive containing video processing tools like FFmpeg, FFprobe, x264, ...
    - These tools are too large (triggering GitHub limits) and need to be extracted separately
    - For 32-bit OS, use `x86-upstreams-encoders.7z`

**Bundled Video Processing Tools**
- `ffmpeg.exe`: video decoding, ffmpeg filters, video frame encoding preview, repart editor divider preview, auto muxing
- `ffprobe.exe`: video source analysis (generates partial encoder parameters, checks format compatibility and corruption)
- `x264[...].exe`: AVC video encoder
- `x265[...].exe`: HEVC video encoder
- `SvtAv1EncApp[...].exe`: AV1 video encoder

> 1cenc with all tools exceeds 350MB, mainly due to FFmpeg and the built-in .NET 9.0 dependency. For a lightweight installation, you can ask AI to help you compile from source.
> For detailed tool descriptions, see the video encoding tool download tutorial: [NazoRip](https://nazorip.site/archives/1482); [GitHub](https://github.com/iAvoe/encoding-tools-download-tutorial)

**Other Tools**
- `x64-AVS-VS-plugins`: AviSynth and VapourSynth video filters (requires AviSynth and VapourSynth to be installed and imported)
- `x64-CloudinarySSIMULACRA2.1|GoogleButteraugli`: image quality scoring tools for previewing encoding parameter impacts live

#### Video Processing Tool Placement

While .exe tools can go anywhere, 1cenc auto-imports them from the following locations:

>     .
>     ├── ①
>     ├── OneColumnEncoder.exe
>     ├── OneColumnEncoder.pdb
>     ├── x64-upstreams-encoders
>     │    └── ②
>     └── 1cenc
>          ├── ③
>          ├── x64-upstreams-encoders
>          │   └── ④
>          ├── x64-AVS-VS-plugins
>          │   └── ...
>          ├── x64-CloudinarySSIMULACRA2.1
>          │   └── ...
>          ├── x64-GoogleButteraugli
>          │   └── ...
>          ├── SourceQueues
>          │   ├── queue_<yyyy-MM-dd>_<hh-mm-ss>.json
>          │   ├── concat_<yyyy-MM-dd>_<hh-mm-ss>.txt
>          │   └── repart_<yyyy-MM-dd>_<hh-mm-ss>.txt
>          └── EncodingLogs
>              ├── upstream_stderr_<yyyy-MM-dd>_<hh-mm-ss>.txt
>              └── dnstream_stderr_<yyyy-MM-dd>_<hh-mm-ss>.txt

---

## AviSynth+ (Optional)

If you want to use AviSynth filters, complete this step.

### Download

- [AviSynth+ Release Page (GitHub)](https://github.com/AviSynth/AviSynthPlus/releases)
  - Select the build target suffix based on your system type
  - x86 CPU + Windows 64bit → AviSynthPlus_x.y.z_yyyymmdd.exe

<img src="./img-all/tools/AviSynth+.png" alt="AviSynth+ Release Page" width=800 />

### Install

<img src="./img-all/tools/AviSynth-Setup.png" alt="AviSynth+ Installation" width=700 />

You can choose to install only AviSynth+ Base

---

## Install Python, VapourSynth (Optional)

If you want to use VapourSynth filters and are using a 64-bit OS, complete this step.

The filters bundled with 1cenc may not be compatible with the latest VapourSynth; if stability is a priority, skip it. However, since newer versions often have better performance, we still recommend them.
- Verified environments: Python 3.13.7, 3.14.7; VapourSynth Core R71, R73, R74

> If the new VapourSynth version encounters compatibility issues, please report via [GitHub Issues](https://github.com/iAvoe/OneColumnEncoder/issues)

### Python Download and Installation

VapourSynth runs on a Python environment; use the table below or directly use 3.14.x
- [Python Download Page—Windows](https://www.python.org/downloads/windows/)

| VapourSynth | Windows Supported Python |
| --- | --- |
| **R71**     | *3.8, 3.13*  |
| **R72**     | *3.8, 3.12+* |
| **R73**     | *3.8, 3.12+* |
| **R74→R80** | *3.12+*      |

When downloading, select the version based on your system architecture (x86/64) and download the "Installer":
| Type | Description | Scope | Recommended |
| --- | --- | --- | --- |
| **Installer** | Traditional `.exe` installer | General Windows users | ✅ |
| **Embeddable package** | Stripped embedded Python runtime ZIP | Software developers, bundling Python with programs | ❌ |
| **MSI package** | Windows Installer `.msi` package | Enterprise deployment, administrators, automated installation | ⚠️ |
| **Installer (MSIX)** | Modern MSIX app package for Windows | Microsoft Store / modern Windows app deployment | ⚠️ |

In the installer, **you MUST check "Add python.exe to Path"**, otherwise VapourSynth cannot call Python

<img src="./img-all/tools/Python3.14.7.png" alt="Python Installation" width=350 />

> Note: If the installer screenshot shows "(64 bit)" text, it means it's correct. If it doesn't show, go back to the download page to check if you picked the wrong version.

### Install

> **R74+ change:** `vspipe.exe` (and `vapoursynth.exe`) are no longer installed to `C:\Program Files\VapourSynth`; they are placed in Python's `Scripts` folder (e.g., `C:\Python313\Scripts\vspipe.exe`). Plugins are also auto-loaded from `<Python>\Lib\site-packages\vapoursynth\plugins` instead of the old `plugins` folder

**Method 1 — pip (Recommended for R74+):**

1. Run `pip install vapoursynth`, then run `vapoursynth config`
2. Open CMD or PowerShell and run `vspipe --version` to verify — `vspipe.exe` is in Python's `Scripts` folder, callable directly since "Add python.exe to Path" was checked

> If other applications cannot locate this VapourSynth installation, run `vapoursynth register-legacy-install` to write installation information to the registry

**Method 2 — Windows installer (R73 and earlier; still provided for R74+):**

- [VapourSynth Release Page (GitHub)](https://github.com/vapoursynth/vapoursynth/releases)
  - Portable: portable version, requires manual installation steps (adding system variables, etc.); not recommended

<img src="./img-all/tools/VapourSynth-R73.png" alt="VapourSynth Release Page" width=800 />

<img src="./img-all/tools/VapourSynth-R73-Install.png" alt="VS Installation" width=900 />

1. Install VapourSynth; the second page of the installer will list Python environments detected on the system
    - If your previously installed Python is not listed, redo the installation
2. Open CMD or PowerShell and run `vspipe --version` to verify (R73 and earlier: `vspipe.exe` is in `C:\Program Files\VapourSynth`)

---

## LSMASH Source Filter Installation (Optional)

AviSynth/VapourSynth uses this filter to fetch video stream content.

1cenc v2.25.32 has bundled the LSMASH source filter, you can skip this step if you don't plan to manually invoke AviSynth/VapourSynth.

- [L-SMASH-Works (GitHub)](https://github.com/HomeOfAviSynthPlusEvolution/L-SMASH-Works/releases/)

<img src="./img-all/tools/L-SMASH-Works.png" alt="L-SMASH release page" width=800 />

**Content within archive:**

<img src="./img-all/tools/L-SMASH-Works-Extract-Archive.png" alt="LSMASH extract" width=350 />

### Filter Placement

Move the `LSMASHSource.dll` within `L-SMASH-Works-rXXXX....7z` into corresponding folders:

```
C:\Program Files (x86)\AviSynth+
├── ...
├── plugins
├── plugins+
│   └── LSMASHSource.dll  ← 32bit
├── plugins64
└── plugins64+
    └── LSMASHSource.dll  ← 64bit

C:\Program Files\VapourSynth            (R73 and earlier)
 ├── ...
 ├── plugins
 │   └── LSMASHSource.dll ← 32/64bit
 ├── python
 ├── sdk
 └── vsrepo

C:\Python313\Lib\site-packages\vapoursynth\plugins   (R74+, pip install)
 └── LSMASHSource.dll ← 32/64bit
```

---

## First Launch

Double-click `1cenc.exe` to open. On first launch, click Confirm to run auto-import:

<img src="./img-en/2-Auto-Import.png" alt="Auto-import prompt" width=400 />

If missed, you can import manually or enable "Run auto-import on next open" in settings.

<img src="./img-en/3-Rerun-Auto-Import.png" alt="Re-run auto-import" width=1000 />

> If you want to open 1cenc.exe from elsewhere, you can create a shortcut or Start Menu entry.

1cenc auto-search will also attempt to locate system-installed VapourSynth and SVFI. The image below shows auto-import capturing 4 extracted and 2 installed tools simultaneously.

<img src="./img-en/4-Import-Result-And-Click-Select.png" alt="Import result" width=550 />

### First Launch — Main Interface Overview

The main interface consists of **titles**, **checklists**, **ItemCards**, and **buttons**. Tool ItemCards select items or open windows depending on their function.

#### Tool ItemCards

Interface building blocks featuring black borders, black text, and light gray backgrounds. They support collapsing, hovering, selection, and error states.
- Once familiar, collapsed state makes UI simpler to use
- If a tool shows an abnormal state (red border), re-import the tool

<img src="./img-en/5-Tool-ItemCard.png" alt="Tool card" width=1000 />

To handle long paths, tool ItemCards provide two display methods:
- A tooltip appearing on hover
- Hint text displayed below upon selection

<img src="./img-en/6-Hover-Hint.png" alt="Hover hint" width=400 />

#### Titles and Buttons

**Titles** show step sequences and instructions, including an expand/collapse button on the right.

<img src="./img-en/7-Main-Page-Title-Buttons.png" alt="Titles and buttons" width=600 />

**Buttons** execute actions or open windows, disabling automatically if prerequisites fail.

> Note: "3. Select dependency file" is for AvsToPipeMod's AviSynth.dll dependency, which can be ignored.

#### Checklist

Checks tool selection, encoding unlock conditions, and potential video source issues.
- The checklist also supports collapse state
- Click list items to view details

<img src="./img-en/8-Checklist.png" alt="Checklist" width=700 />

**4 Checklist Item States:**
- **Not checked** — black text, closed-eye icon: the check item is not relevant to the current workflow and is skipped
- **Passed** — green text, checkmark icon: normal or conditions met
- **Warning** — yellow text, double exclamation icon: may cause abnormal encoding results, but does not disable the "Start Encoding" button
- **Error** — red text, cross icon: base conditions not met or encoding cannot start; disables the "Start Encoding" button

#### Video Source ItemCard and Encoding Config ItemCard

These cards differ visually from the default white-background style due to their unique functions. Video source cards typically open a file selection window when clicked; encoding config cards typically open a configuration window.

<img src="./img-en/9-Source-And-Config-ItemCards.png" alt="Video source and config cards" width=1300 />

**Video Source Card Functions:**
- **Video Source**: select a single video source
- **Video Queue**: select multiple video sources or Blu-ray PLAYLIST folders
- **Video Source Concat**: select multiple video sources, output a concatenated video
- **Video Source Repart**: select a video source folder (multiple sources) or Blu-ray PLAYLIST folder, specify split points, output multiple split or merged-then-split videos (can be simply understood as splitting)

---

### First Launch — Settings Overview

The settings page is the slowest window to open in 1cenc — due to font settings loading.

<img src="./img-en/10-Settings.png" alt="Settings" width=480 />

#### Defaults and Recommended Values

**Overwrite Handling — Cooldown MB Divisor**
- Calculates an overwrite cooldown duration based on file size.
- Recommended keeping default to prevent large files from being easily overwritten; minimum is 1

**Encoding Log TXTs**
- Saves runtime logs from upstream (FFmpeg, VapourSynth) and downstream (x264, x265, SVT-AV1) programs to files.
- Recommended enabling for troubleshooting; the default number is based on common TV Show episode counts (i.e., queue length)

**Auto Muxing**
- Multiplexes encoded video streams into `.mkv` containers.
- Since x265 comes without this capability (only exports `.hevc`) and may not keep frame rate metadata without parameter configuration, so it is recommended to keep x265 enabled
- x264 muxes to `.mp4`, SVT-AV1 muxes to lightweight `.ivf`; these formats have audio compatibility limitations, so disabling auto mux also disables the audio processing mechanism

**Auto Muxing — Audio Processing**
- Due to `.mkv`'s good compatibility and support by Adobe editing software, **single file** and **queue mode** are defaults to copy mode for best quality and fastest processing
- **Concat mode** and **repart mode** involve audio stream editing; some audio streams may not be supported, or may have limited support, so the default is set to re-encode
- Although re-encoding has Opus setting, the default is intentionally set to AAC due to its wider compatibility

---

## First Encode

1. Select FFmpeg
2. Select x264
3. Select a video source
    - 1cenc auto-analyzes new video sources; otherwise, click "Run Video Source Analysis".
    - FFProbe is automatically selected, so no manual selection is needed
4. Click "Start Encoding"
    - 1cenc can automatically name the output file, so manual specification can be skipped

<img src="./img-en/11-Start-First-Encode.png" alt="Start first encoding" width=600 />

Clicking "Start Encoding" opens a parameter dialog supporting right-click text copying.
- The image shows a two-stage structure: **Encoding** → **Muxing**
    - i.e., "**Video Encoding** → **Audio Copy or Encode + Muxing**"
- In **concat mode** and **repart mode**, with auto mux audio processing set to "Re-encode to AAC/Opus", the encoding command becomes a three-stage structure
    - i.e., "**Video Encoding** → **Audio Encoding** → **Muxing**"
    - Parameters like `--master-display` indicate HDR metadata was recognized and converted.

<img src="./img-en/12-Inspect-Encoding-Param.png" alt="Inspect parameters" width=400 />

Confirming hides the main interface to save memory and opens the **Encoding Monitor**:

<img src="./img-en/13-Encoding-Monitor.png" alt="Encoding monitor" width=800 />

### First Encode — Encoding Monitor Overview

**Progress Bar**
- Displays a progress bar if total frames are known; otherwise, shows a barber pole animation.

**Memory Usage**
- Monitors system memory bottlenecks.
- Check if some programs should be closed to free more memory
- If the computer has multiple NUMA nodes, you can theoretically open several encoding processes

**Process Logs**
- Left side: upstream logs (FFmpeg, VapourSynth).
- Right side: downstream encoder logs.
- The divider in the middle can be dragged to resize the two windows
- Three buttons at the bottom can copy the current log text or cycle through font sizes

**Time Calculator**
- View elapsed time, estimated completion time, and other time status
- If the video metadata does not contain total frame count, estimated time information will not be updated

**Rich Text Parsing**
- Recognizes font, color, and other command symbols (SVT-AV1 writes these)

**Save Log**
- Saves the process logs from this encoding session as a `.txt` file in the `1cenc` directory

**Browse and Process Operations**
- **Interrupt Upstream / Downstream Program**
    - The upstream program handles decoding, so it completes more frames than the downstream program (encoder)
    - The choice depends on whether you want to encode a few more frames (interrupt upstream) or do a full stop (interrupt downstream)
- **Close**
    - Unlocked after both upstream and downstream programs have been interrupted / exited

After encoding completes, 1cenc will start the auto mux operation, producing a second segment of upstream program log:

<img src="./img-en/14-Encoding-Monitor-On-Fin.png" alt="Encoding monitor completion state" width=800 />

---

## Second Encode (Full Workflow)

🖱️ <u>Follow the configuration / click sequence shown in the image below to re-run this encoding:</u>

<img src="./img-en/15-Start-Second-Encode.png" alt="Start encoding again" width=1000 />

### Second Encode ④ — Filter Editor Overview

Filter editor buttons unlock after analysis completes, as some lines rely on source data.
- The filter editor automatically selects the tab (the upstream program here is ffmpeg)

<img src="./img-en/16-Filter-Scribe-Modal.png" alt="Filter editor" width=1200 />

Parameters show "N/A" if unneeded; fixes for variable frame rates or non-square pixels generate automatically.

🖱️ <u>Follow the image below to generate a scale-down command using the resolution scaling controls, then paste it into the filter parameter box at the top and click Confirm.</u>

<img src="./img-en/17-Filter-Scribe-Modal-Apply.png" alt="Filter editor apply" width=1200 />


When clicking Confirm to save, an "Overwrite ffprobe JSON" confirmation dialog will appear. This occurs because resolution changes require encoding parameter recalibration.

🖱️ <u>Click "Update ffprobe JSON"</u>

<img src="./img-en/18-Source-Reviser.png" alt="Source reviser" width=350 />

> Note: VapourSynth filter editor supports single-frame filter effect preview

### Second Encode ⑤ — Copy Raw JSON

When 1cenc makes strange checklist judgments or triggers unexpected warnings, you can use this to troubleshoot.

🖱️ <u>(Optional) Open your preferred text editor, paste it in, and inspect it</u>

### Second Encode ⑥ — Output Filename and Path

Previews filename appearance across UI widths to prevent encoding failures, aiding bulk file management.

Set a new filename and specify a new output location here.

<img src="./img-en/19-Output-Filename-And-Path.png" alt="Output settings" width=350 />

### Second Encode ⑦ — Parallelism Scheduling

Configures NUMA node assignments for multi-node processors or custom BIOS setups.

**Limit Upstream / Downstream Program Threads to Physical Core Count**
- Encoders are typically compute-heavy and cache-light.
    - Limiting to physical cores achieves an HPC-style speedup without losing hyperthreading benefits.
- This enhances 1cenc speed and stability over generic encoders.

**Pipe Buffer**
- Theoretically increases cache usage; negligible practical impact, safe to ignore.

🖱️ <u>You can keep the defaults or check all items here, then confirm</u>

<img src="./img-en/20-Parallelism-Settings.png" alt="Parallelism settings" width=500 />

### Second Encode ⑧ — Encoding Parameters (and Preview)

Configure and preview encoder / downstream program parameters here:
1. Select a CRF value using the **CRF Scale** hint.
2. Select a source-relevant preset in **Custom Parameters — Base Parameters**.
3. Set a playback-appropriate keyframe interval in **Custom Parameters — Keyframe Interval Seconds**.
4. (Ignore other settings)
5. Click **Preview** in the right window and wait for completion.
    1. Wait for the current frame encoding to complete
    2. (Optional) Wait for the SSIMULACRA and Butteraugli quality scores in blue text at the bottom right to finish
6. Drag the divider between SOURCE and ENCODE for precise comparison
7. (Optional) Drag the **Frame Position** progress bar to preview again
8. (Optional) Change the **encoder** in the top-left corner of the preview window and preview again

🖱️ <u>Adjust CRF mode parameter values, select base parameters, and keyframe interval according to the instructions above, then click Confirm at the bottom of the left panel</u>

<img src="./img-en/21-Encode-Settings.png" alt="Encoding settings" width=1200 />

### Second Encode — Clip Sampling

Specify a segment of the video to encode. Trims intros/outros for sample testing and quality review.

🖱️ <u>Try using the duration slider to expand the segment to 60 seconds, drag the yellow portion on the timeline to the beginning, and click "Start Sampling"</u>

<img src="./img-en/22-Clip-Sampler.png" alt="Clip sampler" width=450 />

After confirming "Start Sampling", a debug window will pop up, but this time no muxing command will appear.

🖱️ <u>Click Confirm to start encoding</u>

<img src="./img-en/23-Inspect-Sampling-Param.png" alt="Inspect sampling parameters" width=400 />

---

## Basic Workflow Tutorial Complete

**How to Report Issues**
- You can report issues via [GitHub Issues](https://github.com/iAvoe/OneColumnEncoder/issues) or the [NazoRip comment section](https://nazorip.site/archives/1593/). Before reporting, please verify the issue is caused by 1cenc. It is best to include screenshots, runtime log copies, ffprobe logs, or other auxiliary information to aid troubleshooting.