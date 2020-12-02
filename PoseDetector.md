# Pose
Данный признак позволяет задать ограничения на положения объекта на кадре.
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| C | - | ❌ | ❌ | - | - |
## 1. Режимы
### 1.1. Распознавание (Detect)
Не реализовано
### 1.2. Проверка (Check)
Проверят, попадает ли центр объекта в рамки, заданные параметрами. 
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "Pose") тип признака
*  __Weight__ (double, default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, используется в режиме Check.
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __x_min__ (double, default: 0) нижний порог положения по оси OX [0-1].
*  __x_max__ (double, default: 1) верхний порог положения по оси OX [0-1].
*  __y_min__ (double, default: 0) нижний порог положения по оси OY [0-1].
*  __y_max__ (double, default: 1) верхний порог положения по оси OY [0-1].

### 2.3. Пример
Пример использования вместе с признаком [цвета](HistColor). Данная кофигурация признака позволяет производить детектирвоание только в нижней половине изображения.
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="HistColorOrange" Type="HistColor" Histogram="histograms/Orange.yaml"/>    
    
    <Attribute Name="Lower" Type="Pose" x_min="0" x_max="1" y_min="0.5" y_max="1"/>        

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="OrangeStickerBottom" ID="4">              
        <Attribute Type="Detect">HistColorOrange</Attribute>  
        <Attribute Type="Check">Lower</Attribute>
    </SimpleObject>
    
</SimpleObjectBase>
```
![pose negative example](images/ExamplesAttributes/Pose1.png "pose negative attribute example")
![pose positive example](images/ExamplesAttributes/Pose2.png "pose positive attribute example")




