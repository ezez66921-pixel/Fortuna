<div align="center">
  <img src="./fortuna.png" width="116" alt="Fortuna">
  <h1>Fortuna Industries</h1>
  <strong>PC gaming tools, starting with the GeForce GTX 10 series</strong>
  <p><a href="README.md">Русский</a> · <a href="TESTS.md">Test results</a> · <a href="https://github.com/ezez66921-pixel/Fortuna-Industries/issues/new/choose">Report a problem</a></p>
</div>

**Fortuna Industries** brings together PC gaming projects led by **Elps**. We build Windows tools for hardware detection, graphics settings and crash diagnosis. Our first question is how far Pascal GPUs can go once we identify exactly where startup fails.

> **Closed testing · J 3.2**<br>
> Our GTX 1080 passed the Shader Model 6.6 check. The game still crashes. We have yet to verify stable gameplay or measure in-world frame rates. This repository contains project notes and test reports only.

## Projects

**Fortuna Launcher** detects NVIDIA hardware, recommends one of four profiles and keeps a separate shader cache for each GPU. We plan to reuse the hardware checks in future projects.

**Fortuna J** is an unofficial GTA VI compatibility experiment for Windows based on VODKA and larp. In J 3.1 the system runtime reported Shader Model 6.5 on our GTX 1080. A second check with Agility SDK 620 confirmed 6.6. The game then progressed to graphics pipeline creation, where one of four runs reported a GPU hang.

In J 3.2 the Reserve preset puts graphics and compute work on the same queue. We still need to compare it with J 3.1 on the same PC. [Read the test notes](TESTS.md).

## Contribute

If you have a test build, [report a problem](https://github.com/ezez66921-pixel/Fortuna-Industries/issues/new/choose) in English or Russian. Include the last thing you saw and the error code. Remove personal paths and usernames. Please keep game files, saves and full logs private.

## Credits

Elps founded Fortuna Industries and leads development. OpenAI Codex assists with launcher development, testing and log analysis.

Our test build uses skuza’s VODKA fork of larp, cicicitroen’s GTX 10 pack and JamieTheAnything’s MeshEmu. The pack carries fixes from VIctory-Hydra, AMRIATO and darner-nomesh-patch. Thanks to GIMZZY, SpaYco and the OceanDrive community.

Fortuna Industries is independent of Rockstar Games, Take-Two, NVIDIA and the upstream developers. Please report Fortuna issues here.
