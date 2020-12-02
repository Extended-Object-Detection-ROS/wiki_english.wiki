# ArUco 
Признак, распознающий Аруко маркеры. Теория доступна [тут](https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html). 

| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ✔ | ✔ | В виде четырехугольника | ID маркера |

## 1. Режимы
### 1.1. Детектирование (Detect)
Определяет области, содержащие аруко-маркер. Если предоставлены параметры камеры и реальный размер маркера, то локализует маркер в пространстве.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "Aruco") тип признака
*  __Weight__ (double, default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность распознавания, не используется
*  __Contour__ (bool, default: true) Возвращает контур признака если true.
### 2.2. Особые параметры
*  __Dict__ (int, default: 0) Значение от 0 до 20, соответствующее [словарю](https://docs.opencv.org/trunk/d9/d6a/group__aruco.html#gac84398a9ed9dd01306592dd616c2c975). См. таблицу [ниже](ArucoAttribute#24-table-of-supported-dictionaries). Если данный параметр выходит за границы [0;20] то считается равным 0 (DICT_4X4_50).
*  __IDmarker__ (int,, default: -1) Идентификатор маркера, для распознавания. Если установлен в -1, то будут распознаваться все маркеры словаря. 
*  __Length__ (double, default: 0) Реальная длина стороны маркера в метрах. Если значение больше нуля, то производится 3D-локализация маркеров.
### 2.3. Пример
Ниже показан пример с указанием конкретного маркера и любого из словаря.
```xml
<AttributeLib>
    
    <Attribute Name="Aruco4-13" Type="Aruco" Dict="0" IDmarker="13" Lenght="0.082"/>
  
    <Attribute Name="Aruco6" Type="Aruco" Dict="8" IDmarker="-1" Lenght="0.125"/>

</AttributeLib>

<SimpleObjectBase>    
    
    <SimpleObject Name="Aruco4-13" ID="40">              
        <Attribute Type="Detect">Aruco4-13</Attribute>            
    </SimpleObject>  
    
    <SimpleObject Name="Aruco6" ID="41">              
        <Attribute Type="Detect">Aruco6</Attribute>            
    </SimpleObject>  
        
</SimpleObjectBase>
```
![aruco example](images/ExamplesAttributes/Aruco.png "aruco example")
Как видно на изображении выше, только маркер с id 13 распознался из словаря 4x4. 
При известных реальных размерах маркера, система способна определить расстояния до объекта и его поворот.

### 2.4. Таблица поддерживаемых словарей
| No | Dictionary |
| ------ | ------ |
| 0 | DICT_4X4_50  |
| 1 | DICT_4X4_100  | 
| 2 | DICT_4X4_250  |
| 3 | DICT_4X4_1000  |
| 4 | DICT_5X5_50   |
| 5 | DICT_5X5_100   |
| 6 | DICT_5X5_250   |
| 7 | DICT_5X5_1000   |
| 8 | DICT_6X6_50   |
| 9 | DICT_6X6_100   |
| 10 | DICT_6X6_250   |
| 11 | DICT_6X6_1000   |
| 12 | DICT_7X7_50   |
| 13 | DICT_7X7_100   |
| 14 | DICT_7X7_250   |
| 15 | DICT_7X7_1000   |
| 16 | DICT_ARUCO_ORIGINAL   |
| 17 | DICT_APRILTAG_16h5    |
| 18 | DICT_APRILTAG_25h9    |
| 19 | DICT_APRILTAG_36h10    |
| 20 | DICT_APRILTAG_36h11   |
