# Histogram Color 
Признак, позволяющий определить объект по цвету, с использованием гистограммной фильтрации. Теорию гистограмной фильтрации можно посмотреть [тут](https://docs.opencv.org/master/d1/db7/tutorial_py_histogram_begins.html) и [тут](https://docs.opencv.org/3.4/d8/dbc/tutorial_histogram_calculation.html).
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| DC | C | ❌ | ❌ | ✔ | - |
## 1. Режимы
### 1.1. Распознавание (Detect)
Ищет связные области указанного цвета.
### 1.2. Проверка (Check)
Проверяет, удовлетворяет ли заданный процент пикселей объекта заданным параметрам. 
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Основные параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "HistColor") тип признака
*  __Weight__ (double, default: 1) вес признака 
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, используется в режиме Check
*  __Contour__ (bool, default: true) Возвращает контур признака если true.
### 2.2. Особые параметры
*  __Histogram__ (must be provided) Путь к .yaml файлу с гистограммой. Если путь начинается с '/', то он считается глобальным, если нет, то локальным от места расположения базы объектов.

### 2.3. Пример
```xml
<AttributeLib>
    
    <Attribute Name="HistColorPink" Type="HistColor" Histogram="histograms/Pink.yaml"/>

</AttributeLib>

<SimpleObjectBase>    
    
    <SimpleObject Name="PinkSticker" ID="2">              
        <Attribute Type="Detect">HistColorPink</Attribute>            
    </SimpleObject>  
    
</SimpleObjectBase>
```
![hist color example](images/ExamplesAttributes/HistColor.png "Hist color example")

Как можно видеть, при цветовой фильтрации могут присутствовать маленькие области, подходящие по цвету и заданным параметрам. Чтобы их отфильтровать рекомендуется использовать [признак размера на изображении](SizeAttribute)
### 2.4. Утилиты извлечения параметров
 - [Извлечение параметров методом точечного указания цвета](hist_color_params_collector_point)
 - [Извлечение параметров методом указания контура](hist_color_params_collector_contour)


