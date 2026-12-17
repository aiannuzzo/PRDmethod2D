# PRDmethod 2D 1.0

Mechanisms and forces for block masonry with Heyman's model.

PRDmethod 2D computes mechanisms and internal forces of plane assemblies of rigid blocks with the PRD (Piecewise Rigid Displacement) method, in small and in large displacements, with Heyman's model: rigid blocks, no tensile strength, unlimited compressive strength, no sliding. Four analyses are set up in a panel: equilibrium check, displacement capacity under support settlements, load-bearing capacity and pseudo-static seismic analysis.

The program is free for non-commercial research and teaching, with no limit on the number of blocks. This repository holds no source code: it contains this page and the Releases with the installer.

## Download

- Version 1.0.1 for Windows and macOS, release on GitHub: https://github.com/aiannuzzo/PRDmethod2D/releases/tag/v1.0.1
- Official distribution, Zenodo: https://doi.org/10.5281/zenodo.24869073

| File | SHA-256 |
|---|---|
| `PRDmethod2D_1.0.1_setup.exe` | `9c0223209f2534b8720e40cb9c184b378bc34cd7c8de5ca7cb44c5cf579f4ca3` |
| `PRDmethod2D_1.0.1.pkg` | `dc8d3efbd046a92527deecd4f5099cd30e41b845867d6516fe05d732f1299f99` |
| `PRDmethod2D_1.0.1_user_guide_en.pdf` | `b4238f28a685b6751b6bfd351a09b2ea46c0dfced90eed828af801b362412a99` |
| `PRDmethod2D_1.0.1_user_guide_it.pdf` | `94df1ab1ea50019cf775ac425641adbd3e1c7b24064b4f864127b7e03b1a1076` |
| `LICENSE.txt` | `096298ee043f53f52d117795ed092a78a51a14d46e7bf8a31f85656ab8d1ad97` |

Systems: Windows 10 and 11 (64 bit), and macOS 14 Sonoma or later on Macs with an Apple chip (M1 or later). Macs with Intel processors are not supported.

The installer is not signed with a code-signing certificate. At the first run Windows may show "Windows protected your PC": after checking the SHA-256 of the file, click "More info", then "Run anyway".

### macOS

**The installer is not signed or notarized by Apple, so macOS blocks it the first time it is opened. It is allowed once:**

1. Double-click `PRDmethod2D_1.0.1.pkg`. macOS says that it cannot verify it: click "Done".
2. Open System Settings, then Privacy & Security, and scroll down to Security: the message names the file. Click "Open Anyway".
3. Confirm with the password of the user or with Touch ID, then click "Open Anyway" again.

The installer shows the licence and installs the folder `PRDmethod 2D` in `Applications`. If macOS blocks PRDmethod 2D at its first opening, the same steps allow it.

## How to cite

If you use PRDmethod 2D in a publication, please cite PRDmethod 2D through its DOI and the papers listed in the Zenodo record that are relevant to your work. The results pages of the program include the CShape Lab logo. Please retain the logo when reproducing images of the results.

```
Iannuzzo, A. (2026). PRDmethod 2D 1.0: mechanisms and forces for block masonry with Heyman's model. University of Sannio, Benevento, Italy. Zenodo. https://doi.org/10.5281/zenodo.24869073
```

## Licence

The program is distributed under its licence for use (`LICENSE.txt`): free for non-commercial research and teaching. The user guides are distributed under CC BY-NC-ND 4.0. A licence for other uses may be requested from the author.

PRDmethod, Learning Edition, for 3D models and Coulomb friction: https://github.com/aiannuzzo/PRDmethod

Antonino Iannuzzo, University of Sannio, Benevento, Italy. Contact: antonino.iannuzzo@unisannio.it

Copyright © 2026 Antonino Iannuzzo. All rights reserved.
