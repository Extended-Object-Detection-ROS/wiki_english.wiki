# Size 
Данный признак проверяет удовлетворение объекта параметрам размера на изображении.
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| - | C | ❌ | ❌ | ❌ | - |
## 1. Режимы
### 1.1. Детектирование (Detect)
Не реализован.
### 1.2. Проверка (Check)
Проверяет, что площадь объекта превышает (_MinAreaPc_ * image area) и меньше чем (_MaxAreaPc_ * image area).
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Основные параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (must be "Size") тип признака
*  __Weight__ (default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, не используется в данном признаке
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. особые параметры
*  __MinAreaPc__ (default: 0) Минимальный порог отношения площади объекта к площади изображения.
*  __MaxAreaPc__ (default: 100) Максимальный порог отношения площади объекта к площади изображения.

### 2.3. Пример
Пример также содержит описание признака [детектирования по цвету](HistColor), т.к. признак размера должен работать в паре с признаком в режиме детектирвоания. 
```xml
<AttributeLib>
    
    <Attribute Name="HistColorPink" Type="HistColor" Histogram="histograms/Pink.yaml"/>
    
    <Attribute Name="NotFractal" Type="Size" MinAreaPc="0.5" MaxAreaPc="100"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="PinkSticker" ID="2">              
        <Attribute Type="Detect">HistColorPink</Attribute>  
        <Attribute Type="Check">NotFractal</Attribute>
    </SimpleObject>  
    
</SimpleObjectBase>
```
![size example](images/ExamplesAttributes/Size.png "size example")
В [примере](HistColor#23-Пример) признака гистограмной фильтрации можно посмотреть, что без признака размера на изображении присутсвуют нежелательные срабатывания.