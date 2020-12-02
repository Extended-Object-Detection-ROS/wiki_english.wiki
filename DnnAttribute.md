# DNN Attribute
Признак, распознающий образы при помощи [dnn модуля из OpenCV](https://docs.opencv.org/master/d6/d0f/group__dnn.html).
**Минимальная версия OpenCV: 3.4.1 (в то время как ROS Melodic идет с 3.2.0, рекомендуется использовать Noetic)**
Для использования сетей из других фреймворков в этом модуле не требуется их установка.
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | D | ❌ | ❌ | - | ID и имя объекта в сети |
## 1. Режимы
### 1.1. Распознавание (Detect)
Возвращает области с объектами, распознанные СНН, и имеющие вероятность не ниже чем Probability.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "Dnn") тип признака
*  __Weight__ (double, default: 1) вес признака
* __Probability__ (double, 0.75) допустимая вероятность распознавания
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __framework__ (string, must be set) Фреймворк, доступные варианты: _darknet_, _tensorflow_.
*  __weights__ (string, must be set) Путь к файлу весов. См. таблицу ниже для дополнительной информации.
* __config__ (string, must be set) Путь к файлу конфигурации. См. таблицу ниже для дополнительной информации.
* __labels__ (string, default: "") Путь к файлу с именами меток. необязательный параметр, нужен только если треубется фиксировать имя объекта в сети.
* __inputWidth__ (int, default: 300) Ширина входного изображения на сеть. TODO: extract automatically from config
* __inputHeight__ (int, default: 300) Высота входного изображения на сеть. TODO: extract automatically from config
* __obj_id__ (int, default: -1) Идентификатор объекта для распознавания, если -1 то возвращаются все объекты сети.

### 2.3. Пример
```xml
<?xml version="1.0" ?>

<AttributeLib>

    <Attribute Name="COCO_Dnn" Type="Dnn" framework="tensorflow" weights="ssd_mobilenet_v1_coco_2017_11_17/frozen_inference_graph.pb" config="ssd_mobilenet_v1_coco_2017_11_17/config.pbtxt" labels="ssd_mobilenet_v1_coco_2017_11_17/mscoco_label_map.pbtxt" inputWidth="300" inputHeight="300" Probability="0.75" obj_id="-1"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="COCO_dnn_object" ID="60">              
        <Attribute Type="Detect">COCO_Dnn</Attribute>                    
    </SimpleObject>
    
</SimpleObjectBase>
```
![dnn example](images/ExamplesAttributes/Dnn.png "dnn example")
Как можно видеть в примере, за названием признака указывается в фигурных и круглых скобках id и имя образа в сети. Файлы для данного примера приложены к пакету.

### 3. Поддерживаемые фреймворки
| Framework  | Weight File  | Config File  | Label File |
|---|---|---|---|
| DarkNet  | [.weight file](https://pjreddie.com/darknet/yolo/)  | [.cfg file](https://github.com/pjreddie/darknet/tree/master/cfg)  |  |
| TensorFlow  | [frozen_inference_graph.pb files](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf1_detection_zoo.md)  | [generated .pbtxt file](https://github.com/opencv/opencv/wiki/TensorFlow-Object-Detection-API)  | [.pbtxt file](https://github.com/tensorflow/models/tree/master/research/object_detection/data) |



