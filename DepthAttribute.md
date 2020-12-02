# Depth
Псевдо-признак, определяющий по карте глубины расстояния до объекта по его обрамляющему прямоугольнику и считающий перенос (translation) в трехмерные координаты.  В случае, если объект находится вне карты глубины, то перенос не будет добавлен и при отсутствии других атрибутов извлечения расстояния объекту будет добавлен стандартный единичный перенос. 
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| E | - | ✔ | ❌ | - | - |
## 1. Режимы
### 1.1. Распознавание (Detect)
Не реализовано
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Определяет расстоние до объекта и считает вектор переноса в трехмерное пространство до центра объекта.

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (must be "Depth") тип признака
*  __Weight__ (default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность распознавания, не используется.
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __depthScale__ (double, default: 0.001) Соотношение между значением пикселей камеры глубины и реальными единицами измерения.

### 2.3. Пример
__Важно__ в объекте, в котором используется этот признак указать DEPTH в параметре Channel.

```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="COCO_Dnn" Type="Dnn" framework="tensorflow" weights="ssd_mobilenet_v1_coco_2017_11_17/frozen_inference_graph.pb" config="ssd_mobilenet_v1_coco_2017_11_17/config.pbtxt" labels="ssd_mobilenet_v1_coco_2017_11_17/mscoco_label_map.pbtxt" inputWidth="300" inputHeight="300" Probability="0.75" obj_id="-1"/>
    
    <Attribute Name="DepthKinect" Type="Depth" depthScale="0.001"/>    
    
</AttributeLib>

<SimpleObjectBase>             
    
    <SimpleObject Name="COCO_dnn_object_depth" ID="64">              
        <Attribute Type="Detect">COCO_Dnn</Attribute>
        <Attribute Type="Extract" Channel="DEPTH">DepthKinect</Attribute>                  
    </SimpleObject>    
    
</SimpleObjectBase>
```
![depth example](images/ExamplesAttributes/Depth.png)


