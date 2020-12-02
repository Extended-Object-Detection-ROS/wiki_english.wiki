# Узлы пакета Extended Object Detection
## 1. Основные узлы
__1.1. [extended_object_detection_node](extended_object_detection_node)__

Основной узел данного пакета. Выполняет распознавание объектов.

## 2. Утилиты извлечения параметров
__2.1. [hsv_color_params_collector](hsv_color_params_collector)__

Позволяет определить параметры признака [пороговой цветовой фильтрации](HsvColor).

__2.2. [hist_color_params_collector_point](hist_color_params_collector_point)__

Позволяет определить параметры признака [гистограмной цветовой фильтрации](HistColor) указанием области посредством точки.

__2.3. [hist_color_params_collector_contour](hist_color_params_collector_contour)__

Позволяет определить параметры признака [гистограмной цветовой фильтрации](HistColor) указанием области посредством контура.

__2.4. [hough_circle_params_collector](hough_circle_params_collector)__

Позволяет определить параметры признака [детектора окружностей преобразованием Хафа](HoughAttribue).

__2.5. [blob_params_collector](blob_params_collector)__

Позволяет определить параметры признака [детектора пятен](BlobAttribute).

## 3. Вспомогательные узлы

__3.1. offline_video__

Распознает объекты на загруженном видео и сохраняет видео с результатами распознавания.