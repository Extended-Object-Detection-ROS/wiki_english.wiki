# Qr
Признак, распознающий QR-коды средствами OpenCV. __Вместо него рекомендуется использовать [QrZbarDetector](QrZbarDetector), т.к. данный способен обнаружить только один код на изображении (в случае нескольких кодов на изображении работа не предсказуема), плохо работает с повторами и искажениями. 

**Не работает с OpenCV 3.2.0 (default in Melodic)**
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ❌ | ❌ | ✔ | Закодированная информация |
## 1. Режимы
### 1.1. Распознавание (Detect)
Возвращает области с QR-кодом. Способен распознать только один код на изображении.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (string, must be "Qr") тип признака
*  __Weight__ (double, default: 1) вес признака
* __Probability__ (double, 0.75) допустимая вероятность распознавания, не используется
*  __Contour__ (bool, default: true) Возвращает контур признака если true.
### 2.2. Особые параметры
отсутствуют

### 2.3. Пример
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="QrcodeCV" Type="Qr"/>
    
</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="QRcode" ID="70">                   
        <Attribute Type="Detect">QrcodeCV</Attribute>        
    </SimpleObject>
    
</SimpleObjectBase>
```
![qr code example](images/ExamplesAttributes/QR.png)
