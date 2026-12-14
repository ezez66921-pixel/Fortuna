# Fortuna J · 14 декабря 2026

[Русский](README.md) · [English](README.en.md)

**GTX 1080 8 GB · Ryzen 7 5700X · 16 GB RAM · Windows 10 · NVIDIA 560.94**

В J 3.1 пройден тест DirectX 12, Shader Model 6.6 через Agility SDK 620, Binding Tier 3 и Wave32. Из девяти полученных файлов журнала пять уникальны. Один относится к проверке без запуска игры. Остальные четыре запуска завершились самостоятельно.

| J 3.1 preset | Resolution | Last observed frame | Exit | GPU hang confirmed |
| --- | --- | ---: | --- | --- |
| Баланс / Balanced | 1920 × 1080 | 1802 | 0xCFFFFFFF | Unknown |
| Баланс / Balanced | 1920 × 1080 | 1031 | 0x887A0005 | Yes, 0x887A0006 |
| Качество / Quality | 1920 × 1080 | 1112 | 0xCFFFFFFF | Unknown |
| Резерв / Reserve | 1280 × 720 | 1148 | 0xCFFFFFFF | Unknown |

Номер кадра взят из сообщений о создании графических конвейеров. По нему нельзя определить игровой FPS. Причину трёх завершений с кодом 0xCFFFFFFF установить пока не удалось.

## Следующий тест / Next test

Сравнить «Резерв» в J 3.1 и J 3.2 на одном ПК с одинаковой версией драйвера. Отметить состояние кэша, время до загрузки мира или вылета, код завершения и наличие строки `host queues: one` в J 3.2. Если драйвер обновился, повторить базовый тест.

Compare Reserve in J 3.1 and J 3.2 on the same PC and driver. Record cache state, time to gameplay or crash, exit code and whether J 3.2 logs `host queues: one`. Repeat the baseline if the driver changes. Frame numbers above identify pipeline events and cannot establish gameplay FPS.
