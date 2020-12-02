# Haar Cascade
Данный признак реализует распознавание [каскадами Хаара](https://docs.opencv.org/3.4/db/d28/tutorial_cascade_classifier.html). OpenCV содержит ряд уже обученных [каскадов](https://github.com/opencv/opencv/tree/master/data/haarcascades), а также предоставляет утилиты для их [обучения](https://docs.opencv.org/master/dc/d88/tutorial_traincascade.html).
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ❌ | ❌ | ❌ | - |
## 1. Режимы
### 1.1. Распознавание (Detect)
Находит области, определенные с помощью каскадов Хаара.
### 1.2. Проверка (Check)
Не реализовано.
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Основные параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "HaarCascade") тип признака
*  __Weight__ (double, default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, для данного признака не используется
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __Cascade__ (must be implemented) Путь к  XML-файлу, содержащую каскад. Если путь начинается с '/', то он считается глобальным, если нет, то локальным от места расположения базы объектов.
### 2.3. Пример
```xml
<AttributeLib>
    
    <Attribute Name="HaarFace" Type="HaarCascade" Cascade="cascades/haarcascade_frontalcatface_extended.xml"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="Face" ID="10">              
        <Attribute Type="Detect">HaarFace</Attribute>            
    </SimpleObject>  
    
</SimpleObjectBase>
```
![haar example](images/ExamplesAttributes/Haar.png "haar example")

