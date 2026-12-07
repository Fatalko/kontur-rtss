# Контур для RTSS

Однострочный игровой оверлей для RivaTuner Statistics Server. Блоки CPU, GPU и FPS различаются цветом фона. Макет рассчитан на 2560×1440 и расположен по центру в 5 пикселях от верхнего края. Шрифт — Inter Bold.

![Оверлей «Контур» с демонстрационными показателями](preview.png)

## Показатели

| Блок | Что отображает |
| --- | --- |
| CPU | Загрузка и температура процессора, занятая оперативная память |
| GPU | Загрузка и температура видеокарты, объём занятой VRAM и её температура, обороты вентилятора в RPM |
| FPS | Частота кадров, 1% low, время кадра в миллисекундах и его график |

Температура VRAM и обороты GPU доступны, если видеокарта передаёт эти данные в RTSS. Основной источник температуры VRAM — RTSS, резервный — HWiNFO с включённым Shared Memory Support.

## Установка

1. Установи RTSS с плагином `OverlayEditor.dll` и шрифт Inter. [Загрузить Inter](https://rsms.me/inter/)
2. Скачай [`Kontur.ovl`](Kontur.ovl?raw=1) и скопируй его в папку `Plugins\Client\Overlays` внутри каталога RTSS. Путь при стандартной установке приведён ниже.

   ```text
   C:\Program Files (x86)\RivaTuner Statistics Server\Plugins\Client\Overlays
   ```

3. В RTSS открой **Setup → Plugins**, включи `OverlayEditor.dll`, выдели его в списке и нажми **Setup**.
4. В редакторе выбери **Layouts → Load** (**Оверлеи → Загрузить**) и открой `Kontur.ovl`.
5. Убедись, что для игры включены **Show On-Screen Display** и **On-Screen Display support**.

## Настройка 1% low

В MSI Afterburner включи **Framerate 1% Low** на вкладке **Monitoring** и оставь Afterburner запущенным. В RTSS включи **Enable benchmark mode** и выбери **Ring** для параметра **Percentile buffer**. Если пока нет данных, поле показывает `--`. [Настройки бенчмарка RTSS](https://github.com/realHfde/Huffdee-RTSS-Overlays-and-Rainmeter-Skins#benchmark-tip)

Если появляется отдельная оранжевая строка статистики RTSS, отключи **Show own statistics** в профиле игры.

## Вдохновение

Порядок блоков и цветовые акценты вдохновлены оверлеями HuffDee. [Репозиторий HuffDee](https://github.com/realHfde/Huffdee-RTSS-Overlays-and-Rainmeter-Skins)
