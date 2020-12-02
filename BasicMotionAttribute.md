# BasicMotion
Признак детектирует движение путем сравнения двух последующих кадров. Подходит только для стационарного наблюдения.
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ❌ | ❌ | ✔ | - |
## 1. Режимы
### 1.1. Распознавание (Detect)
Определяет на изображении области, различающиеся между последующими кадрами.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "BasicMotion") тип признака
*  __Weight__ (double, default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность детектирования, не используется
*  __Contour__ (bool, default: true) Возвращает контур признака если true.

### 2.2. Особые параметры
отсутствуют

### 2.3. Пример
```xml
<AttributeLib>
    
    <Attribute Name="NotFractal" Type="Size" MinAreaPc="0.5" MaxAreaPc="100"/>
    
    <Attribute Name="BasicMotion" Type="BasicMotion"/>

</AttributeLib>

<SimpleObjectBase>        
    
    <SimpleObject Name="Motion" ID="30">              
        <Attribute Type="Detect">BasicMotion</Attribute>            
        <Attribute Type="Check">NotFractal</Attribute>
    </SimpleObject>  
    
</SimpleObjectBase>
```
![motion example](images/ExamplesAttributes/Motion.gif "motion example")




