<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="Cinema Camera Rig" width="480">
  </picture>
</p>

# Real cinema cameras and lenses in Houdini 21.

Cinema Camera Rig builds a USD camera in Solaris that frames, focuses, distorts and moves like a real camera with a real lens on it.

<br>

<a href="#01-install"><img src="assets/readme/install-the-rig.svg" alt="Install the rig" height="64"></a>

<sub>v3.5 on <code>main</code>. The latest tagged release is v3.4 · Houdini 21.0 on Windows 10 or 11<br>Nothing to compile. The ten tools come ready built.</sub>

<br>

> [!WARNING]
> **Updating from v3.3? Check your old OBJ camera moves.** v3.4 corrected the units for lag and damping, so they can play back differently. Animate the new **Target Pan**, **Tilt** and **Roll** controls instead.

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Get the rig into Houdini |
| **[02 Use it](#02-use-it)** | Put a camera in your scene |
| **[03 Cameras and lenses](#03-cameras-and-lenses)** | Pick a camera body and lens |
| **[04 When you get stuck](#04-when-you-get-stuck)** | Fix something that isn't working |
| **[05 Reference](#05-reference)** | Read the design, limits and license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Get the repo**

In PowerShell:

```powershell
git clone https://github.com/JosephOIbrahim/Houdini_Camera_Rig_System.git
cd Houdini_Camera_Rig_System
```

Put it somewhere permanent. Houdini loads the rig from this folder.

<br>

**2. Run the installer**

```powershell
.\scripts\install_package.ps1
```

<br>

**3. Restart Houdini**

<br>

<details>
<summary><strong>What the installer changes, and how to undo it</strong></summary>

<br>

It links two small package files into your `houdini21.0/packages` folder. If you already have a `cinema_camera_rig.json` there, it is backed up first.

| Flag | What it does |
|:---|:---|
| `-ForceCopy` | Copies the files, for when links aren't allowed |
| `-Targets <path>` | Installs only into the folders you name |
| `-Uninstall` | Removes the files and restores your latest backup |

Links need Windows Developer Mode. Without it, the installer copies and warns you.

**To check it worked,** run this in Houdini's Python Shell. It should print your repo folder.

```python
import os
print(os.environ.get("CINEMA_CAMERA_REPO"))
```

</details>

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Use it

**1. Add the rig.** In `/stage`, press **Tab** and choose **Cinema Camera Rig LOP**.

**2. Pick a camera.** On the **Preset** tab, choose a body and click **Apply Preset**.

**3. Look through it.** Click **Look Through Camera**.

<br>

```mermaid
flowchart TD
    accTitle: What the rig does with your choices
    accDescr: You pick a body and lens. The rig builds the USD camera, adds weight to its movement, and connects the lens shader. You render in Karma.
    A["You pick a<br/>body and lens"] --> B["USD camera<br/>built"]
    B --> C["Weight added<br/>to moves"]
    C --> D["Lens shader<br/>connected"]
    D --> E["You render<br/>in Karma"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Cinema Camera Rig. Gray is you.</sub>

<br>

**Render with Karma CPU for lens effects.** The lens shader is checked there. Karma XPU is untested.

**Working in `/obj`?** Use **Cinema Camera Rig** there and animate **Target Pan**, **Tilt** and **Roll**.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Cameras and lenses

**Bodies:** ARRI ALEXA 35, Mini LF and 65, Sony VENICE 2, RED V-RAPTOR 8K VV and Blackmagic URSA Cine 12K LF.

| Lenses | Focal lengths | Where the numbers come from |
|:---|:---|:---|
| **Cooke Anamorphic/i S35** | Ten, 25 to 300 mm | Cooke's datasheet |
| **Cooke Anamorphic/i Full Frame Plus** | Seven, 25 to 135 mm | Partly estimated |

<br>

**Distortion, breathing and pupil values are estimates for every lens.** Cooke doesn't publish them. Each lens file marks which numbers are estimated.

**[See every spec](docs/guide.md#camera-body-presets-six-2026-professional-cinema-rigs)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 When you get stuck

| What you see | Try this first |
|:---|:---|
| **No rig in the Tab menu** | Restart Houdini, then run the installer again |
| **The installer can't make links** | Run it with `-ForceCopy` |
| **`ModuleNotFoundError: cinema_camera…`** | An older copy is in the way. Run `scripts/bootstrap_v3_build.py` in Houdini |
| **No lens effects in XPU** | Switch to Karma CPU |

**[More fixes](docs/guide.md#troubleshooting)** · **[Report a bug](https://github.com/JosephOIbrahim/Houdini_Camera_Rig_System/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Lens tables, design, the ten tools, roadmap and version history |
| **[Rebuild and test](docs/guide.md#step-5-optional--end-to-end-build--verify-in-one-paste)** | Build everything from source and run the checks |
| **[Release notes](https://github.com/JosephOIbrahim/Houdini_Camera_Rig_System/releases)** | What changed in v3.4 |

<br>

### License

[MIT](LICENSE). © 2026 Joseph Ibrahim.
