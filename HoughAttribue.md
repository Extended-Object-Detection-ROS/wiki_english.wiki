# Hough Attribute 
Признак, реализующий распознавание преобразованием Хафа. На данный момент реализовано распознавание [линии](https://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/hough_lines/hough_lines.html) и [окружности](https://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/hough_circle/hough_circle.html).
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ❌ | ❌ | ❌ | - |
## 1. Режим
### 1.1. Детектирование (Detect)
Находит области с линиями или окружностями.
### 1.2. Проверка (Check)
Не реализовано.
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "Hough") тип признака
*  __Weight__ (double, default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, не используется в данном признаке
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __HoughType__ (int, default: 0) Тип преобразования Хафа, 0 для распознавания окружностей и 1 для линий. 
*  __dp__ (double, default: 1) Особые параметры настройки распознавания окружностей. См ниже.
*  __md__ (double, default: 10) Особые параметры настройки распознавания окружностей. См ниже.
*  __p1__ (double, default: 200) Особые параметры настройки распознавания окружностей. См ниже.
*  __p2__ (double, default: 100) Особые параметры настройки распознавания окружностей. См ниже.
*  __mr__ (double, default: 0) Особые параметры настройки распознавания окружностей. См ниже.
*  __Mr__ (double, default: 0) Особые параметры настройки распознавания окружностей. См ниже.

Для получения особых параметров распознавания окружности рекомендуется воспользоваться утилитой [hough_circle_params_collector](hough_circle_params_collector).
### 2.3. Пример
```xml
<AttributeLib>

    <Attribute Name="HoughCircle" Type="Hough" HoughType="0" dp="1" md="10" p1="142" p2="30" mr="0" Mr="0"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="Circle" ID="20">              
        <Attribute Type="Detect">HoughCircle</Attribute>            
    </SimpleObject>  
    
</SimpleObjectBase>
```
![hough good example](images/ExamplesAttributes/Hough1.png "hough good example")
![hough bad example](images/ExamplesAttributes/Hough2.png "hough bad example")

К сожалению преобразование Хафа трудно настроить так, чтобы оно не выдавало ложных срабатываний. 
### 2.4. Утилиты извлечения параметров
 - [Утилита извлечения параметров окружностей.](hough_circle_params_collector)
