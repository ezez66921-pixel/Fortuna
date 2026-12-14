# Fortuna · 14 декабря 2026

[Русский](README.md) · [English](README.en.md)

<a id="drive"></a>
## Elps · 13 декабря 2026 · Build A

**GTX 1060 6 GB · Ryzen 5 5600 · 16 GB RAM**

![GTX 1060 base FPS over 450 seconds](assets/drive.svg)

| Время / Elapsed | Интервалы / Samples | Base FPS | 1% low | Max ms |
| --- | ---: | ---: | ---: | ---: |
| 0:00–7:30 | 7 570 | 16.82 | 4.34 | 1 321 |
| 2:00–4:00 | 2 491 | 20.76 | 15.59 | 131 |
| 4:30–7:30 | 2 567 | 14.26 | 3.29 | 1 313 |

Два коротких участка входят в общий замер. География маршрута не размечена. Каждый столбец на графике показывает базовый FPS за пять секунд. Зелёным отмечены отрезки от 16 FPS. Для среднего FPS делим 7 570 на 450,005 секунды. Для 1% low берём 76 самых длинных интервалов и делим 1 000 000 на их среднее в микросекундах.

Both excerpts are part of the same drive. Each bar covers five seconds, with mint marking at least 16 base FPS. Locations were not timestamped. The CSV lists frame intervals in microseconds, in order. To reproduce the summary with Python 3, run this from the repository root.

~~~python
from pathlib import Path
from statistics import mean

rows = Path("results/gtx1060-a.csv").read_text().splitlines()[1:]
us = list(map(int, rows))
slow = sorted(us, reverse=True)[:round(len(us) / 100)]
print(len(us), sum(us) / 1e6, 1e6 / mean(us), 1e6 / mean(slow), max(us))
~~~

[CSV](results/gtx1060-a.csv) · Build A · 7,570 intervals · Base frames only

<a id="gtx1080"></a>
## GTX 1080 · J 3.1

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

<a id="score"></a>
## Шкала Fortuna / Milestones

50 из 100 — внутренняя оценка готовности первого стабильного теста на Pascal. Баллы за этап начисляем целиком после подтверждения. Шкала не измеряет долю написанного кода, FPS или место среди других проектов.

Build A earned 20 points for entering the world. The score tracks verified milestones toward a stable Pascal test. It does not rank ports or predict performance.

| Этап / Milestone | Баллы / Points |
| --- | ---: |
| Лаунчер определяет карту и применяет профиль / Detect GPU and apply preset | 10 / 10 |
| Подтверждены возможности DirectX на Pascal / Verify DirectX features on Pascal | 10 / 10 |
| Игра начинает создавать графические конвейеры / Reach pipeline creation | 10 / 10 |
| Загрузить мир и получить управление / Load into a playable world | 20 / 20 |
| Проехать 10 минут по городу без вылета / Complete a 10-minute city drive | 0 / 20 |
| Трижды повторить маршрут с замерами FPS и времени кадра / Repeat three times with frame data | 0 / 15 |
| Повторить тест на второй модели GTX 10 / Reproduce on a second Pascal GPU | 0 / 15 |

<a id="ports"></a>
## Ориентиры GTX и RTX / Reference results

| GPU | Тест / Test | VODKA | LarpCity | Fortuna |
| --- | --- | ---: | ---: | --- |
| GTX 1060 6 GB | Build A, 450 s | — | — | 16.82 FPS |
| GTX 1080 Ti | 1080p, Balanced, рендер 1120 × 624 | ~23.5 FPS | 13.6–17.8 FPS с GTX10 pack | Нет теста / Untested |
| GTX 1080 | J 3.1, 720p и 1080p | — | — | Вылеты / Crashes |
| RTX 3070 8 GB | 1080p, DLSS Quality, RT, 120 s city median | 30.4 FPS | 25.4 FPS | Нет теста / Untested |

Источники — документация исходной сборки VODKA. В разделе «How it runs» файла <code>pascal/README.md</code> авторы сравнивают разные участки мира на GTX 1080 Ti. В основном <code>README.md</code> приведён городской тест VODKA v0.4.0 и LarpCity v1.2.6-rc.2 на RTX 3070 с Ryzen 5 7600, профилем Series S и прогретым кэшем. В обоих случаях генерация кадров отключена. Это замеры авторов VODKA. Прямого сравнения с Fortuna на одинаковом оборудовании пока нет.

Source: the VODKA build documentation, Pascal “How it runs” and main v0.4.0 benchmark sections. The GTX 1080 Ti runs used different locations. The RTX 3070 comparison used LarpCity v1.2.6-rc.2, a Ryzen 5 7600, Series S settings and warm caches. Frame generation was off. These are upstream figures. We have no matched Fortuna benchmark yet.
