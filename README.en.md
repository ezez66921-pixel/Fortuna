<div align="center">
  <img src="./fortuna.png" width="116" alt="Fortuna">
  <h1>Fortuna</h1>
  <strong>How far can your GTX still go?</strong>
  <p><a href="README.md">Русский</a> · <a href="TESTS.md">Test results</a> · <a href="https://github.com/ezez66921-pixel/Fortuna/issues/new/choose">Report a problem</a></p>
</div>

**Fortuna** is an independent development project led by Elps. We build PC tools and launchers, work on graphics and game compatibility, and diagnose crashes on real hardware.

Our flagship project, **Fortuna J**, is an unofficial effort to bring GTA VI to PCs with older graphics cards. We are starting with GeForce GTX 10. Our goal is a repeatable drive across the city on Pascal, including after a restart.

## Road to stable gameplay on Pascal · 30 / 100

![30 of 100 milestone points](progress.svg)

**Closed testing · J 3.2 · 14 December 2026**<br>
Our GTX 1080 passed DirectX checks and reached graphics pipeline creation. All four J 3.1 runs crashed. J 3.2 tests a single GPU queue. The next milestone is to load the world and take control of the character.

[Scoring](TESTS.md#score) · [GTX and RTX reference results](TESTS.md#ports)

This repository contains progress reports and test plans. It does not distribute game files or installers.

## Projects

**Fortuna Launcher** detects NVIDIA hardware, recommends one of four profiles and keeps a separate shader cache for each GPU. We plan to reuse the hardware checks in future projects.

**Fortuna J** is an unofficial GTA VI compatibility experiment for Windows based on VODKA and larp. In J 3.1 the system runtime reported Shader Model 6.5 on our GTX 1080. A second check with Agility SDK 620 confirmed 6.6. The game then progressed to graphics pipeline creation, where one of four runs reported a GPU hang.

In J 3.2 the Reserve preset puts graphics and compute work on the same queue. We still need to compare it with J 3.1 on the same PC. [Read the test notes](TESTS.md).

## Contribute

If you have a test build, [report a problem](https://github.com/ezez66921-pixel/Fortuna/issues/new/choose) in English or Russian. Include the last thing you saw and the error code. Remove personal paths and usernames. Please keep game files, saves and full logs private.

## Credits

Elps founded Fortuna and leads development. OpenAI Codex assists with launcher development, testing and log analysis.

Our test build uses skuza’s VODKA fork of larp, cicicitroen’s GTX 10 pack and JamieTheAnything’s MeshEmu. The pack carries fixes from VIctory-Hydra, AMRIATO and darner-nomesh-patch. Thanks to GIMZZY, SpaYco and the OceanDrive community.

Fortuna is independent of Rockstar Games, Take-Two, NVIDIA and the upstream developers. Please report Fortuna issues here.
