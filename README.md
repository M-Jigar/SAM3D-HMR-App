# SAM3D Human Mesh Recovery | Desktop App

*Quick Demo Gif Here*

<!-- Badges -->
<p align="center">
  <a href="#requirements--compatibility"><img alt="Platform: Windows 10 / 11 x64" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-blue?style=flat-square&labelColor=black"></a>
  <a href="#requirements--compatibility"><img alt="NVIDIA GPU with 8 GB VRAM" src="https://img.shields.io/badge/NVIDIA%20GPU-8%20GB%20VRAM-blue?style=flat-square&labelColor=black&logo=nvidia&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: EULA" src="https://img.shields.io/badge/license-EULA-blue?style=flat-square&labelColor=black"></a>
  <br>
  <a href="#requirements--compatibility"><img alt="Blender 4.2+" src="https://img.shields.io/badge/Blender-4.2%2B-blue?style=flat-square&labelColor=black&logo=blender&logoColor=white"></a>
  <a href="#requirements--compatibility"><img alt="Cinema 4D 2023+" src="https://img.shields.io/badge/Cinema%204D-2023%2B-blue?style=flat-square&labelColor=black&logo=cinema4d&logoColor=white"></a>
  <a href="#requirements--compatibility"><img alt="Daz Studio 6 with Genesis 8, 8.1 and 9" src="https://img.shields.io/badge/Daz%20Studio-6%20%C2%B7%20Genesis%208%20%2F%208.1%20%2F%209-blue?style=flat-square&labelColor=black"></a>
</p>

<!-- Quick Links -->
<p align="center">
  <a href="https://oblvyn.gumroad.com/l/sam3d-hmr-app"><strong>Buy</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#limitations">Limitations</a> ·
  <a href="docs/PATCH_NOTES.md">Patch Notes</a> ·
  <a href="docs/SETTINGS_DOC.md">Settings Doc</a>
</p>

A Windows app/wrapper based on SAM 3D Body to extract/reconstruct human mesh from images. 
Exports rig, mesh and a calibrated camera to a standalone GLB or DCCs like Blender, Cinema 4D and Daz Studio 6 (pose transfer to Genesis 8/9 figures). <br>

SAM 3D Body can be accessed in multiple ways like via ComfyUI setups or Meta's official web interface but I couldn't find any desktop app solution for it and the official webapp doesn't do justice to the amazing features SAM 3D Body provides; it doesn't even export the calibrated camera or rig in the downloaded file.

So I made it more accessible through this app with additional features. Setting up everything was a lot of technical work for a normal artist so I tried to make it simple with an **Auto Setup** feature.

*Quick Demo Gif Here*

<a id="unsigned-exe-note"></a>

> [!IMPORTANT]
> The .exe is not code-signed. Code-signing certificates are costly for a small indie app, so **Windows SmartScreen or Smart App Control will show "Windows protected your PC" or may block the installer or app from running at all.**
>
> Smart App Control is a very wrongly implemented feature by Windows. It blocks any app under the "untrusted publisher" label. **I recommend turning it off via `Windows Security > App & Browser Control > Smart App Control settings > Off`**, for this app and in general too. They're killing the incentive among indie devs to make and distribute desktop apps because of this feature.
>
> This is nothing to worry about, I am a 3D artist myself and am not here to exploit anyone. You can always reach out to me via my social links in profile or [HERE](https://bio.site/oblvyn).

<br>

# Features

- Runs completely local on your NVIDIA GPU. No account, no license check, and nothing leaves the PC.
- Sets up all dependencies in one click. *(No Python or Node.js needed. Everything is bundled or downloads automatically!)*
- **Direct export options to Blender, Cinema 4D or pose transfer to selected Genesis 8/9 figure in Daz Studio 6.**
- No AI credits or subscription hassle, only a one-time purchase fee.
- Free access to all future updates.
- Custom designed Teenage Engineering/Dieter Rams inspired UI, because the internet has enough AI-slop dashboards.

<br>

# Requirements & Compatibility 

**System Requirements:**

- Windows 10/11 64-bit.
- NVIDIA GPU with about 8 GB of VRAM (GTX 900 to RTX 50 series) and a recent driver. *(No AMD GPU, as CUDA doesn't work on it)*
- Disk space: about 1 GB for the app plus the dependencies download. *(approx. 10 GB)*
- Internet, only for Auto Setup.

**DCC Compatibility:**

- Blender 4.2 LTS or newer
- Cinema 4D 2023 or newer
- Daz Studio 6 only (not 4.x) with Genesis 8, 8.1 and 9.

<br>

# Installation

1. Download the latest version's installer from your product page.
1. Run the installer.
1. Choose a location to unpack the files to.
1. Start the app using `SAM3D-HMR.exe`.

> [!IMPORTANT]
> **Windows SmartScreen or Smart App Control will show "Windows protected your PC" or may block the installer or app from running at all.**
>
> Please read the [Unsigned Executable Note](#unsigned-exe-note) for why it happens and how to avoid this.

### Updating:

<!-- PENDING! -->

The app is completely portable.

- Download the latest release zip.

- Except `Python/` folder extract everything into the folder where previous version is, choose `replace all`. <br>

This way you don't have to re-download all the models and only the changed files are replaced. <br>
You can replace the `Python/` folder too but it doesn't change for minor patches and has a lot of small files which will tank the extraction process for no reason. <br>

> [!IMPORTANT]
>**You only have to replace `Python/` folder if I explicitly mention it on the download page, that is when the app has any major changes.**

<br>

# Usage

1. On first launch the app offers to run **Auto Setup**, which sets up PyTorch, the models and the SAM3D backend. Click **Yes**. It downloads ~7 GB *(~9 GB on disk)* into the app's folder, so wait while it finishes. *(If you skip it, you can run Auto Setup from Settings later.)*

1. Drag-drop or browse image(s) with a human in it. *(multiple humans not supported yet)*

1. Choose destination.

1. Run.

**Blender & C4D**:

1. Install plugin.

1. Restart the DCC. (for Blender, enable add-on from `Preferences > Add-ons`)

1. Hit Run.

**Daz**: *(One image per run, only the pose and camera are transferred.)*

1. Install plugin.

1. Hit Run.

1. Select a figure, then run the `Apply SAM3D` script from the Content Library's Scripts folder or wherever you installed the plugin.

Images are processed one after another. The AI models stay loaded between images and runs. <br>
**If you move the app folder, you will have to install the plugins again.**

<br>

# NOTES

- **Output For Blender & C4D:**

    It will be an untextured body-model mesh, with no clothes or hair.

    A 127-joint [Momentum Human Rig (MHR)](https://github.com/facebookresearch/MHR), not Mixamo or Rigify.

    Pose-corrective shape keys and `SAM3D_BodyShape`.

    The rig is meant for small pose tweaks. You can animate it, but not for highly detailed animations.

- **Output For Daz:**

    The app works in transfer mode.

    It will retarget the generated MHR to the selected Genesis figure's skeleton and match the pose as accurately as possible.

    If `CAMERA + BG` is checked it will still send the calibrated camera but the Genesis figure won't match the source silhouette, obviously.

<br>

# Known Limitations

- **CUDA only:** SAM3D runs on CUDA only, so an NVIDIA GPU with at least 8 GB VRAM is required.

- **One Human Per Image (can be improved):** Works correctly with only one human in the image because no ViTDet or any other human detector is implemented yet, so the app currently uses the whole image as the bounding box.

- **FOV Estimation:** On heavily cropped images or extreme lenses, MoGe's estimated FOV may still need minor manual adjustment.

- **Supported Image Formats:** jpg, png, webp, bmp, tif.

- Images dragged from a web page don't work yet.

- **Taskbar pinning:** Pinning the running app pins `pythonw.exe` because the launcher starts the bundled Python. Instead, pin a shortcut to `SAM3D-HMR.exe`.

<br>

# License

The app is commercial software under the end user license agreement in [LICENSE](LICENSE): one license per person, no redistribution.

The Blender add-on (`dcc_plugins/blender/SAM3D-HMR-Link`) is the exception. It's licensed under the GNU GPL, version 2 or later (see the `LICENSE` file in its folder), as Blender expects of add-ons.

SAM 3D Body, DINOv3, MoGe, their model weights, and the bundled Python packages are third-party components under their own licenses. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). SAM 3D Body and its weights are under Meta's SAM License, which you agree to by running Auto Setup or using the app.

This is an unofficial project and is not affiliated with or endorsed by Meta, Maxon or the Blender Foundation.
