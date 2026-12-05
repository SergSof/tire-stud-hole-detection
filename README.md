# Машинное зрение для шипования шин

**Задача:** находить центры отверстий под шипы на изображении шины. Для установки требовалось позиционирование с допуском ±1 мм.

## Как устроено решение

1. **Найти отверстия.** Первая модель YOLO находит отверстия на общем кадре шины.
2. **Уточнить центры.** Для каждого найденного отверстия вырезается область 256 × 256 пикселей. Вторая модель YOLO уточняет положение отверстия на этом фрагменте. Координаты возвращаются в систему координат исходного кадра.

Общий кадр позволяет найти все кандидаты, а отдельные фрагменты позволяют уточнить центр, не уменьшая весь кадр до размера входа второй модели.

## Результат

Решение работает в составе установки. На этапе наладки для реализованной части был достигнут требуемый допуск ±1 мм. Видео показывает работу установки, но не является протоколом измерений точности.

## Демонстрация

![Кадр работающей установки для шипования шин](installation.jpg)

[Скачать полное видео с GitHub (MP4, 6:29)](https://github.com/SergSof/tire-stud-hole-detection/releases/download/demo-v1/tire-studding-demo.mp4) · [Смотреть в Google Drive](https://drive.google.com/file/d/1QT-qLi-baOU4Xo3MGja5Wmln1d57yQNn/view?usp=drivesdk) · [Описание проекта в «Сетке»](https://setka.ru/posts/01a23c59-36ed-7a63-aba2-444738f91b44)

---

**English summary.** An industrial computer-vision case study for tire studding. A first YOLO detector locates stud holes in the full frame; a second YOLO model refines each position in a 256 × 256 crop. The required positioning tolerance of ±1 mm was achieved during commissioning for the implemented vision component.

Сергей Кондратов
