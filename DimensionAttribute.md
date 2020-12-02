# Dimension
Признак проверки соотношения сторон объекта.
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| C | - | ❌ | ❌ | ❌ | - |
## 1. Режимы
### 1.1. Детектирование (Detect)
Не реализовано
### 1.2. Проверка (Check)
Проверят, принадлежит ли отношение ширины и высоты объекта диапазону _minRatio_ ~ _maxRatio_.
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Основные параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "Dimension") тип признака
*  __Weight__ (double, default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, не используется
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  _minRatio_ (double, default: 1.0) нижний порог отношения ширины к высоте
*  _maxRatio_ (double, default: 1.0) верхний порог отношения ширины к высоте

### 2.3. Пример
Ниже приведен пример использования данного признака вместе с признаком цвета.  Обратите внимание что детектирование происходит в мягком режиме, что позволяет определить второй объект также, однако с коэффициентом уверености в 0.5.
```xml
<AttributeLib>
    
    <Attribute Name="HistColorBrightYellow" Type="HistColor" Histogram="histograms/BrightYellow.yaml"/>    
    
    <Attribute Name="Square" Type="Dimension" minRatio="0.9" maxRatio="1.1"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="YellowStickerSquared" ID="3" Mode="Soft" Probability="0.5">              
        <Attribute Type="Detect">HistColorBrightYellow</Attribute>
        <Attribute Type="Check">Square</Attribute>            
    </SimpleObject>  

</SimpleObjectBase>

```
![dimention example](images/ExamplesAttributes/Dimention.png "Dimention example")

