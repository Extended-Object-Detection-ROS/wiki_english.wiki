# RoughDist
Псевдо-признак, грубо определяющий расстояние до объекта при известной его ширине или высоте. На адекватный результат можно расчитывать только в случае, когда объект всегда распознается под неизменным ракурсом. 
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
*  __Type__ (must be "RoughDist") тип признака
*  __Weight__ (default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность распознавания, не используется.
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __realWidth__ (double, default: 0.0) Реальная ширина объекта.
*  __realHeight__ (double, default: 0.0) Реальная высота объекта. Используется если высота инициализирована нулем.

### 2.3. Пример
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="HistColorPink" Type="HistColor" Histogram="histograms/Pink.yaml"/>
    
    <Attribute Name="StickerRoughDist" Type="RoughDist" realWidth="0.075"/>    
    
</AttributeLib>

<SimpleObjectBase>  
      
    <SimpleObject Name="PinkSticker" ID="2">              
        <Attribute Type="Detect">HistColorPink</Attribute>  
        <Attribute Type="Check">NotFractal</Attribute>
    </SimpleObject>
    
    <SimpleObject Name="PinkStickerRoughDist" ID="7">              
        <Attribute Type="Detect">HistColorPink</Attribute>  
        <Attribute Type="Extract">StickerRoughDist</Attribute>
    </SimpleObject>
    
</SimpleObjectBase>
```
![rough hist attribute example](images/ExamplesAttributes/RoughDist.png)
Сравнение объектов, с добавлением данного псевдо-признака. В rviz PinkSticker отрисовывается на расстоянии 1м от камеры (что означает что расстояние не известно), в то время как PinkStickerRoughDist на меньшем расстоянии, что соотвествует действительности.


