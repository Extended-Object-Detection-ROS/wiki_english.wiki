# TensorFlow Attribute 
Данный признак использует API библиотеки [TensorFlow](https://www.tensorflow.org/) для поиска объекта методом сверточных нейронных сетей. 
Чтобы пользоваться данным признаком, требуется установить Tensorflow для использования в приложениях, написанных на C++. **Однако рекомендуется вместо данного признака использовать признак [DnnAttribute](DnnAttribute), позволяющий также использовать сверточные нейронные сети, в том числе и обученные при помощи Tensorflow**
## 1. Режимы
### 1.1. Детектирование (Detect)
Возвращает области с объектами, распознанные СНН, и имеющие вероятность не ниже чем _Probability_.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано

## 1. XML-описание
### 1.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя атрибута
*  __Type__ (string, must be "TensorFlow") тип атрибута
*  __Weight__ (double, default: 1) вес атрибута
*  __Probability__ (double, default: 0.75) допустимая точность распознавания
*  __Contour__ (bool, default: true) Не используется для данного признака
### 1.2. Особые параметры
*  __graph__ (string, must be provided) Путь к файлу frozen_inference_graph.pb file of CNN. Рабочие варианты могут быть загружены [отсюда](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf1_detection_zoo.md) и [отсюда](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md). Если путь начинается с '/', то он считается глобальным, если нет, то локальным от места расположения базы объектов.
*  __labels__ (string, must be provided) Путь к файлу лейблов (обычно расширения .pbtxt). Для сетей выше лейблы можно скачать [отсюда](https://github.com/tensorflow/models/tree/master/research/object_detection/data). Если путь начинается с '/', то он считается глобальным, если нет, то локальным от места расположения базы объектов. **В данной версии лейблы не используются, но нужны для определения id интересующих объектов.**
*  __obj_id__ (int, must be provided) Идентификатор объекта для распознавания, если -1 то возвращаются все объекты сети.
### 1.3. Пример
```xml
<Attribute Name="Cup" Type="TensorFlow" obj_id="47" graph="ssd_mobilenet_v1_coco_2018_01_28/frozen_inference_graph.pb" labels="ssd_mobilenet_v1_coco_2018_01_28/mscoco_label_map.pbtxt"/>
```


