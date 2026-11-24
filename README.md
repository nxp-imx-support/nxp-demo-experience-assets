# GoPoint for i.MX Applications Processors - Assets

[![License badge](https://img.shields.io/badge/License-Proprietary-red)](./LICENSE.txt)
[![Target badge](https://img.shields.io/badge/Target-i.MX_Applications_Processors-blue)](https://www.nxp.com/products/processors-and-microcontrollers/arm-processors/i-mx-applications-processors:IMX_HOME)
![Content badge](https://img.shields.io/badge/Content-Models%20%7C%20Media%20%7C%20Patches-lightgrey)

> **NOTE:** The NXP Demo Experience is now GoPoint for i.MX Applications Processors.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Release Information](#release-information)
- [Repository Structure](#repository-structure)
- [Architecture](#architecture)
- [Process Flow](#process-flow)
- [Asset Categories](#asset-categories)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Configuration](#configuration)
- [Building the Project](#building-the-project)
- [Running the Project](#running-the-project)
- [Examples](#examples)
- [Command Reference](#command-reference)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Support](#support)
- [Contributing](#contributing)
- [Licensing](#licensing)

## Overview

NXP's *GoPoint for i.MX Applications Processors* unlocks a world of possibilities. This user-friendly
application launches pre-built examples shipped with the Linux BSP, giving you hands-on experience with
the capabilities of your i.MX SoC. GoPoint targets anyone who wants to showcase the features of NXP SoCs.

The application examples included in GoPoint are easy to run for users of all skill levels, which makes
complex use cases accessible to everyone. Some examples require basic knowledge of Evaluation Kit (EVK)
setup, such as changing Device Tree Blob (DTB) files.

This is a public repository of assets for GoPoint applications that run on NXP Semiconductor's i.MX
Applications Processor Evaluation Kits (EVKs). It holds the machine learning models, labels, anchors,
images, videos, audio clips, voice-intent build artifacts, and MCUXpresso SDK patches that the GoPoint example
applications download or reference at run time. This repository does not contain the launcher application
or the example scripts. See [Related Documentation](#related-documentation).

## Features

- Pre-trained TensorFlow Lite models, including Neutron-converted variants for i.MX 95 and i.MX 952.
- Label, anchor, and box-prior files used by the machine learning examples.
- Reference images, videos, and audio clips used as example inputs.
- Voice Intent Technology (VIT) model headers for the voice and smart kitchen examples.
- MCUXpresso SDK patches that add the low-power audio detection demos for the i.MX 93 Cortex-M33 core.
- Per-model license and origin tracking in [`models/README.md`](./models/README.md).

## Release Information

This repository is released as part of the GoPoint framework, which is compatible with the i.MX family
Linux BSP available at [IMXLINUX](https://www.nxp.com/IMXLINUX). GoPoint and its bundled applications ship
in the binary demo files published on that page.

Alternatively, include GoPoint and its applications in your own Yocto image by adding the
`packagegroup-imx-gopoint` package group. This package group is already included in the `imx-full-image`
image when the `fsl-imx-xwayland` distribution is selected on supported devices.

```text
packagegroup-imx-gopoint
```

The table below lists the GoPoint framework components for the `lf-6.18.54_2.2.0` release. Use the branch
of this repository that matches the release you are working with, because asset URLs in the download
manifest embed the branch name.

| Name | Branch |
|---|---|
| `nxp-demo-experience` | `lf-6.18.54_2.2.0` |
| `nxp-demo-experience-demos-list` | `lf-6.18.54_2.2.0` |
| `nxp-demo-experience-assets` | `lf-6.18.54_2.2.0` |
| `meta-nxp-demo-experience` | `wrynose-6.18.54-2.2.0` |

### Changes in the lf-6.18.54_2.2.0 release

- Added Neutron-converted model variants for i.MX 937: `face_detection_ptq_neutron_937.tflite`,
  `face_landmark_ptq_neutron_937.tflite`, `iris_landmark_ptq_neutron_937.tflite`, and
  `yolov4_tiny_smk_call_neutron_937.tflite`.
- Added `images/imx937_dms_info.jpeg`, the Driver Monitoring System information image for i.MX 937.
- Recompiled the i.MX 95 and i.MX 952 Neutron models with eIQ Neutron SDK 3.3.0.

### Changes in the lf-6.18.37_2.1.0 release

- Added Neutron-converted model variants for i.MX 952: `face_detection_ptq_neutron_952.tflite`,
  `face_landmark_ptq_neutron_952.tflite`, `iris_landmark_ptq_neutron_952.tflite`, and
  `yolov4_tiny_smk_call_neutron_952.tflite`.
- Renamed the previous single-target Neutron models to carry an explicit SoC suffix. Files that were
  named `*_neutron.tflite` in `lf-6.18.20_2.0.0` are now named `*_neutron_95.tflite`. Update any
  download manifest entry or script that still refers to the old `*_neutron.tflite` names.
- Added `images/imx952_dms_info.jpeg`, the Driver Monitoring System information image for i.MX 952.

For the list of supported boards, see the
[supported boards table in meta-nxp-demo-experience](https://github.com/nxp-imx-support/meta-nxp-demo-experience/blob/wrynose-6.18.54-2.2.0/README.md#supported-boards).

For the per-application SoC support matrix, see the
[example applications package](https://github.com/nxp-imx-support/nxp-demo-experience-demos-list).

## Repository Structure

```text
nxp-demo-experience-assets/
├── models/                     # TensorFlow Lite models, labels, anchors, box priors
│   ├── README.md               # Per-model license and origin table
│   ├── *.tflite                # Models, including *_neutron_95 and *_neutron_952 variants
│   ├── *.elf                   # Low-power Cortex-M33 detection binaries
│   ├── coco_labels.txt         # Label files
│   ├── anchors.txt             # Anchor definitions
│   └── box_priors.txt          # Box priors
├── images/                     # Reference and background images
│   ├── background.jpg
│   ├── background_landscape.jpg
│   ├── imx8mp_dms_info.jpeg    # DMS information images per SoC
│   ├── imx93_dms_info.jpeg
│   ├── imx95_dms_info.jpeg
│   ├── imx952_dms_info.jpeg
│   └── small_dog.jpg
├── videos/                     # Example input videos
│   ├── detect_example.mov
│   ├── id_example.mov
│   └── pose_example.mov
├── audios/                     # Example input audio clips
│   ├── snoring_0.wav
│   ├── snoring_1.wav
│   ├── no_snoring_0.wav
│   └── no_snoring_1.wav
├── build/                      # Voice Intent Technology (VIT) model artifacts
│   ├── demo-experience-ebike-vit/
│   ├── demo-experience-smart-kitchen/
│   ├── demo-experience-voice-demo/
│   └── demo-experience-voice-player/
├── patches/                    # MCUXpresso SDK patches for low-power audio examples
│   ├── 0001-Add-low-power-baby-crying-glass-breaking-detection-d.patch
│   └── 0001-Add-low-power-kws-detection-demo.patch
├── licenses/                   # Third-party license texts
├── LICENSE.txt                 # Repository license
├── SW-Content-Register.txt     # Software content register
└── SBOM-*.spdx.json            # Software bill of materials
```

## Architecture

This repository is a content source. The diagram below shows its position relative to the launcher and
the example applications package.

```mermaid
graph LR
    A["nxp-demo-experience<br/>GoPoint launcher"] --> B["nxp-demo-experience-demos-list<br/>example scripts + downloads.json"]
    B -- "alt_url entries" --> C["nxp-demo-experience-assets<br/>(this repository)"]
    C --> C1["models/<br/>tflite, labels, anchors"]
    C --> C2["images/ videos/ audios/<br/>example inputs"]
    C --> C3["build/<br/>VIT model headers"]
    C --> C4["patches/<br/>MCUXpresso SDK patches"]
    C1 --> D["Example runs on i.MX EVK"]
    C2 --> D
```

*Figure 1. The example applications package resolves asset downloads against this repository.*

## Process Flow

```mermaid
flowchart TD
    S["Example application starts on the EVK"] --> T["Script looks up the required asset<br/>in downloads.json"]
    T --> U{"Is the asset already<br/>cached on the target?"}
    U -- Yes --> Y["Example uses the cached asset"]
    U -- No --> V["Download from the primary url"]
    V --> W{"Download succeeded?"}
    W -- No --> X["Fall back to alt_url in<br/>nxp-demo-experience-assets"]
    X --> Z["Verify the SHA checksum"]
    W -- Yes --> Z
    Z --> Y
```

*Figure 2. Asset resolution flow, derived from the primary URL, alternate URL, and checksum fields in the
download manifest of the example applications package.*

## Asset Categories

| Directory | Contents | Approximate size | Consumed by |
|---|---|---:|---|
| `models/` | TensorFlow Lite models, labels, anchors, box priors | 140 MB | Machine learning examples |
| `videos/` | Detection, identification, and pose example clips | 119 MB | Machine learning examples |
| `build/` | VIT model headers and metadata per voice example | 7.9 MB | Voice, voice player, e-bike, and smart kitchen examples |
| `patches/` | MCUXpresso SDK patches for low-power baby cry, glass break, and KWS detection | 11 MB | Low-power machine learning examples |
| `images/` | Backgrounds, reference photos, per-SoC DMS information images | 1.1 MB | Machine learning and multimedia examples |
| `audios/` | Snoring and non-snoring reference clips | 192 KB | Snoring detection example |

Several models are provided in multiple forms: a plain quantized variant plus Neutron-converted variants
such as `*_neutron_95.tflite` and `*_neutron_952.tflite` for the corresponding i.MX targets. Select the
variant that matches your target SoC.

## Prerequisites

| Requirement | Notes |
|---|---|
| Git | Required to clone this repository |
| Network access | Required if the examples download assets at run time instead of using a local copy |
| Disk space | About 280 MB for the checked-out working tree, plus Git history. The largest files are the example videos, at 35 MB to 43 MB each |
| i.MX Applications Processor EVK | Needed only to consume the assets in a running example |

This repository does **not** use Git LFS. There is no `.gitattributes` file, and the models, videos, and
other binaries are committed directly as regular Git objects, so a plain `git clone` retrieves them with
no extra tooling.

To obtain an evaluation kit, see
[i.MX Applications Processors](https://www.nxp.com/products/processors-and-microcontrollers/arm-processors/i-mx-applications-processors:IMX_HOME).

## Getting Started

Most users do not need to clone this repository. The GoPoint example applications download the assets they
need automatically. Clone the repository only if you want a local copy of the assets, or if you are
updating them.

1. Clone the repository.

   ```bash
   git clone https://github.com/nxp-imx-support/nxp-demo-experience-assets.git
   cd nxp-demo-experience-assets
   ```

2. Check out the branch that matches your BSP release. Asset paths are release-specific, so the branch
   must match the release that your example applications package refers to. For the
   `lf-6.18.54_2.2.0` release, use the `lf-6.18.54_2.2.0` branch.

   ```bash
   git checkout lf-6.18.54_2.2.0
   ```

3. Confirm the working tree state.

   ```bash
   git status
   ```

4. To reduce download size when you only need the history of one branch, clone with a shallow history
   instead.

   ```bash
   git clone --depth 1 --branch lf-6.18.54_2.2.0 https://github.com/nxp-imx-support/nxp-demo-experience-assets.git
   ```

## Installation

There is nothing to install. This repository is a content source, and the assets are consumed in one of
two ways.

### Automatic download by an example application

The example applications resolve each asset through the download manifest in the example applications
package, which supplies a primary URL, an alternate URL that points at this repository, and a SHA
checksum.

### Manual copy to an EVK

To place an asset on a board yourself, copy it over with `scp`. Replace `<EVK_IP_ADDRESS>` with the IP
address of your board.

```bash
scp models/coco_labels.txt root@<EVK_IP_ADDRESS>:
```

To place an asset where the example applications look for it, copy it into the on-target download cache
instead. The example applications cache every downloaded asset in `/opt/gopoint-apps/downloads`, as
defined by the `DOWNLOAD_FOLDER` constant in `scripts/utils.py` in the example applications package. An
asset that is already present under that path with the expected file name is used as-is, and no download
is attempted.

```bash
scp models/coco_labels.txt root@<EVK_IP_ADDRESS>:/opt/gopoint-apps/downloads/
```

To inspect the cache on the board, list that directory.

```console
root@imx95evk:~#  ls /opt/gopoint-apps/downloads/
```

## Configuration

Assets in this repository are referenced by the `downloads.json` manifest in the example applications
package. Each manifest entry names the asset, a primary URL, an alternate URL in this repository, and a
SHA checksum. The alternate URL embeds the release branch, as in the following example.

```json
{
  "coco_labels.txt": [
    {
      "name": "coco_labels.txt",
      "url": "https://github.com/google-coral/test_data/raw/master/coco_labels.txt",
      "alt_url": "https://github.com/nxp-imx-support/nxp-demo-experience-assets/raw/lf-6.18.54_2.2.0/models/coco_labels.txt",
      "sha": "52852394f9acf1faa39526a5f010e89a17f91f98"
    }
  ]
}
```

Because the branch name appears in the alternate URL, an asset added on one branch is not visible to a
release that points at a different branch. Keep the manifest and this repository aligned per release.
When a release branch is created, confirm that every `alt_url` in the manifest names the matching branch
of this repository.

## Building the Project

This repository contains binary and data assets, so there is no build step. The `build/` directory holds
pre-generated Voice Intent Technology model artifacts rather than build scripts.

To verify the integrity of an asset against the checksum recorded in the download manifest, compute its
SHA-1 hash and compare it with the `sha` field.

```bash
sha1sum models/coco_labels.txt
```

The `build/` directory contains pre-generated Voice Intent Technology model artifacts, one subdirectory
per voice example. These artifacts are produced with NXP's VIT model generation tooling rather than from
this repository. For the current status of voice support, see
[VOICE](https://www.nxp.com/design/software/embedded-software/voice-technology:VOICE); note that the
GoPoint User Guide states that voice functionality is no longer supported for any application that uses
voice as of the `lf-6.18.20_2.0.0` release.

## Running the Project

This repository is not executable. Use the assets through GoPoint or through the example applications
package. See [Related Documentation](#related-documentation).

To confirm an asset is reachable before running an example, fetch it directly.

```bash
curl -fSLO https://github.com/nxp-imx-support/nxp-demo-experience-assets/raw/lf-6.18.54_2.2.0/models/coco_labels.txt
```

## Examples

List the available models on your host after cloning.

```bash
ls models/*.tflite
```

Inspect which Neutron variants exist for a given model family.

```bash
ls models/ | grep neutron
```

The command above returns the Neutron-converted models for this release.

```console
face_detection_ptq_neutron_95.tflite
face_detection_ptq_neutron_952.tflite
face_landmark_ptq_neutron_95.tflite
face_landmark_ptq_neutron_952.tflite
iris_landmark_ptq_neutron_95.tflite
iris_landmark_ptq_neutron_952.tflite
mobilenet_v1_1.0_224_quant_uint8_float32_neutron_95.tflite
ssdlite_mobilenet_v2_coco_quant_uint8_float32_no_postprocess_neutron_95.tflite
ultraface_slim_uint8_float32_neutron_95.tflite
yolov4_tiny_smk_call_neutron_95.tflite
yolov4_tiny_smk_call_neutron_952.tflite
```

Apply a low-power example patch. These patches target the **MCUXpresso SDK for i.MX 93**, not the Linux
kernel: they add new Cortex-M33 demo applications under `boards/mcimx93evk/demo_apps/` and touch
`devices/MIMX9352/drivers/fsl_clock.h`. Run the command from the root of your MCUXpresso SDK tree, and
adjust the path to this repository.

```bash
git apply /path/to/nxp-demo-experience-assets/patches/0001-Add-low-power-kws-detection-demo.patch
```

The two patches add the following demo applications.

| Patch | Adds | Target |
|---|---|---|
| `0001-Add-low-power-kws-detection-demo.patch` | `boards/mcimx93evk/demo_apps/lp_kws_detection` | i.MX 93 EVK Cortex-M33 |
| `0001-Add-low-power-baby-crying-glass-breaking-detection-d.patch` | `boards/mcimx93evk/demo_apps/lp_baby_detection` | i.MX 93 EVK Cortex-M33 |

The patch files do not record an MCUXpresso SDK release string, so match your SDK tree against the
metadata the patches themselves carry. Both patches were authored on 20 May 2024, they bundle FreeRTOS
Kernel V10.4.3, their generated `CMakeLists.txt` files use MCUXpresso CMake format version 2.0
(`MCUXPRESSO_CMAKE_FORMAT_MAJOR_VERSION 2`, `MCUXPRESSO_CMAKE_FORMAT_MINOR_VERSION 0`), and they expect
an `MIMX9352` device header at `rev. 1.0, 2021-11-16`. Use an i.MX 93 EVK SDK from that period, and
confirm the patch applies before building.

```bash
git apply --check patches/0001-Add-low-power-kws-detection-demo.patch
```

If that check reports a conflict in `devices/MIMX9352/drivers/fsl_clock.h`, your SDK is a different
revision than the one the patch was generated against. Ask for the exact SDK release on the
[NXP Community](https://community.nxp.com/) forums.

## Command Reference

| Task | Command |
|---|---|
| Clone the repository | `git clone https://github.com/nxp-imx-support/nxp-demo-experience-assets.git` |
| Shallow clone the release branch | `git clone --depth 1 --branch lf-6.18.54_2.2.0 https://github.com/nxp-imx-support/nxp-demo-experience-assets.git` |
| Switch to the release branch | `git checkout lf-6.18.54_2.2.0` |
| Check working tree state | `git status` |
| Fetch the latest changes | `git pull` |
| List the models | `ls models/*.tflite` |
| Find Neutron model variants | `ls models/ \| grep neutron` |
| Verify an asset checksum | `sha1sum models/coco_labels.txt` |
| Download an asset directly | `curl -fSLO https://github.com/nxp-imx-support/nxp-demo-experience-assets/raw/lf-6.18.54_2.2.0/models/coco_labels.txt` |
| Copy an asset to the EVK | `scp models/coco_labels.txt root@<EVK_IP_ADDRESS>:` |
| Copy an asset into the on-target cache | `scp models/coco_labels.txt root@<EVK_IP_ADDRESS>:/opt/gopoint-apps/downloads/` |
| Apply a low-power example patch | `git apply patches/0001-Add-low-power-kws-detection-demo.patch` |
| Check a patch before applying it | `git apply --check patches/0001-Add-low-power-kws-detection-demo.patch` |

## Troubleshooting

| Symptom | Likely cause | Suggested action |
|---|---|---|
| An example reports that a model is missing | The asset was not downloaded, or the target has no network access | Verify connectivity, then check the entry in the download manifest |
| An asset download returns 404 | The alternate URL points at a branch that does not contain the asset | Confirm the release branch in the alternate URL matches a branch of this repository |
| A `*_neutron.tflite` file is not found | The models were renamed in this release to carry an SoC suffix | Use the `*_neutron_95.tflite` or `*_neutron_952.tflite` name instead |
| Checksum verification fails | The downloaded file does not match the recorded `sha` value | Delete the cached file, download again, then compare with `sha1sum` |
| A Neutron model fails to load | The variant does not match the target SoC | Use the `_neutron_95` or `_neutron_952` variant that matches your board |
| A patch fails to apply | The patch is being applied to the Linux kernel, or to a different MCUXpresso SDK version | Apply it from the root of an MCUXpresso SDK for i.MX 93 tree, then confirm the SDK version with the repository owner |
| Cloning is very slow | This repository stores large binary assets | Use `git clone --depth 1 --branch lf-6.18.54_2.2.0` |

## Related Documentation

- [GoPoint for i.MX Applications Processors](https://github.com/nxp-imx-support/nxp-demo-experience) (launcher application)
- [GoPoint for i.MX Applications Processors - Example Applications Package](https://github.com/nxp-imx-support/nxp-demo-experience-demos-list)
- [meta-nxp-demo-experience](https://github.com/nxp-imx-support/meta-nxp-demo-experience) (Yocto meta layer and supported boards table)
- [Model licenses and origins](./models/README.md)
- [i.MX Applications Processors](https://www.nxp.com/products/processors-and-microcontrollers/arm-processors/i-mx-applications-processors:IMX_HOME) - information on how to get an evaluation kit
- [Software content register](./SW-Content-Register.txt)

## Support

Use the [NXP Community](https://community.nxp.com/) forums for all questions and issue reports about
i.MX Linux and GoPoint, including problems with a specific asset. The NXP Community forums are the
supported channel for this project.

When you report an asset issue, include the following so it can be reproduced:

- The asset path in this repository, for example `models/coco_labels.txt`.
- The branch of this repository the asset was fetched from, for example `lf-6.18.54_2.2.0`.
- Your board and SoC, and the BSP release you are running.
- The example application that failed, and the full console output.

## Contributing

This repository is not open to external contributions. It is released by NXP as part of the i.MX Linux
BSP, and assets are added or replaced through the internal NXP release process.

If you have found a problem with an asset or want to request an asset update, report it on the
[NXP Community](https://community.nxp.com/) forums rather than opening a pull request. See
[Support](#support) for the information to include.

For reference, when an asset is added or replaced internally, the download manifest in the example
applications package must be kept in sync, including the URL and the SHA checksum, and the license and
origin of any third-party asset must be recorded in [`models/README.md`](./models/README.md) and
[SW-Content-Register.txt](./SW-Content-Register.txt).

## Licensing

This repository is licensed under the
[LA_OPT_Online Code Hosting NXP_Software_License](./LICENSE.txt) license. Some assets are under their own
open-source licenses. Refer to the [SW-Content-Register.txt](./SW-Content-Register.txt) file for more
information.

Per-model licenses and attributions are listed in [`models/README.md`](./models/README.md). Third-party
license texts are collected in the [`licenses/`](./licenses) directory.
