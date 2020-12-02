# QrZbarAttribute
Признак, распознающий QR-коды с помощью библиотеки [Zbar](http://zbar.sourceforge.net/).
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ✔ | ✔ | ✔ | Закодированная информация |
## 1. Режимы
### 1.1. Распознавание (Detect)
Возвращает области с QR-кодами.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано, извлечение информации автоматически происходит в режиме распознавания

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "QrZbar") тип признака
*  __Weight__ (double, default: 1) вес признака
* __Probability__ (double, 0.75) допустимая вероятность распознавания, не используется
*  __Contour__ (bool, default: true) Возвращает контур признака если true.
### 2.2. Особые параметры
*  __Info__ (string, default: "") Если не пустая строка, то возвращаются только QR-коды несущие указанную информацию.
*  __Lenght__ (double, default: -1) Сторона реального кода в метрах, если больше 0, то позволяет локализовать код в пространстве.

### 2.3. Пример
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="QrcodeZbar" Type="QR_ZBAR" Lenght="0.1" Info=""/> 
    
</AttributeLib>

<SimpleObjectBase> 
    
    <SimpleObject Name="QRcodeZbar" ID="71">                   
        <Attribute Type="Detect">QrcodeZbar</Attribute>        
    </SimpleObject>
    
</SimpleObjectBase>
```
![qr zbar example](images/ExamplesAttributes/QRZbar.png)
Оси поворота относительно кода определены следующим образом

![qr axis](images/ExamplesAttributes/QRZbarAxis.png)