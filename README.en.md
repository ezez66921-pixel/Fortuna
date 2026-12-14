![Fortuna by Elps](assets/fortuna.svg)

<p align="center"><a href="README.md">Русский</a>　 ·　 <b>English</b>　 ·　 <a href="TESTS.md">Test notes</a>　 ·　 <a href="TESTS.md#ports">GTX and RTX</a>　 ·　 <a href="https://github.com/ezez66921-pixel/Fortuna/issues/new/choose">Report an issue</a></p>

# GTA VI on a GTX 1060. A drive with Elps

**Fortuna** is an independent development project led by Elps. We build PC tools, work on graphics and investigate game compatibility. Our flagship project brings GTA VI to older NVIDIA hardware.

**On 13 December 2026, Elps reached the open world on a GTX 1060 6 GB.** Our founder recorded a 7 minute 30 second drive on experimental build A. We measured 7,570 frame intervals.

![Elps on GTX 1060. Average 16.82 FPS, 1% low 4.34 FPS, longest frame 1.32 seconds](assets/drive.svg)

One two-minute segment averaged **20.76 FPS**. The final three minutes averaged **14.26 FPS**. Across the drive, 23 frames took over 250 ms, including two that lasted over a second. Detailed textures sometimes arrived late while driving.

[Drive analysis](TESTS.md#drive)　·　[Frame intervals in CSV](results/gtx1060-a.csv)

## Road to stable gameplay on Pascal　 ·　 50 / 100

![50 milestone points out of 100](progress.svg)

**Next milestone — a ten-minute city drive without a crash.** The [score](TESTS.md#score) tracks achievements across builds. The earlier GTX 1060 result has yet to be reproduced on the GTX 1080 with J 3.1.

| Area | Completed | Next test |
| --- | --- | --- |
| **Fortuna J** | The Agility SDK 620 check confirmed Shader Model 6.6 on GTX 1080. | Try one GPU queue for graphics and compute in J 3.2. |
| **Fortuna Launcher** | Hardware detection, four presets, separate GPU caches and launch logs. | Compare runs using the same preset and driver. |
| **Performance** | Recorded the drive and investigated four crashes on a second PC. | Repeat one route three times, then try another Pascal GPU. |

## Test journal

<details>
<summary><b>14 December · J 3.2 · Why test a single GPU queue?</b></summary>

All four J 3.1 runs on the GTX 1080 crashed. DirectX confirmed a GPU hang in one run. The other three remain unexplained. J 3.2 uses one queue in the Reserve preset. [Results and next test](TESTS.md#gtx1080).

</details>

<details>
<summary><b>13 December · Build A · Understanding the FPS counter</b></summary>

Elps observed around 15 base FPS and 30 with frame generation in the city, and 20 and 40 outside it. Locations were not timestamped. The chart above counts base frames only.

</details>

## Contribute

Testing is closed. This repository contains reports and plans. No game files or installers are included.

If you have a test build, [report an issue](https://github.com/ezez66921-pixel/Fortuna/issues/new/choose) in English or Russian. Include the GPU, driver, build, preset and last event before the crash. Remove private paths and usernames. Keep full logs and game files private.

## Credits

Elps founded Fortuna and leads development. OpenAI Codex assists with launcher development, testing and log analysis.

Our test build uses skuza’s VODKA fork of larp, cicicitroen’s GTX 10 pack and JamieTheAnything’s MeshEmu. The pack carries fixes from VIctory-Hydra, AMRIATO and darner-nomesh-patch. Thanks to GIMZZY, SpaYco and the OceanDrive community.

Fortuna is independent of Rockstar Games, Take-Two, NVIDIA and the upstream developers. Please report Fortuna issues here.
