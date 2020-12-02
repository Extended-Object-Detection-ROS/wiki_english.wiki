# Blobs
Признак, детектирующий пятна средствами [OpenCV](https://docs.opencv.org/4.2.0/d0/d7a/classcv_1_1SimpleBlobDetector.html).
| Режимы | Оценка точности | 3D-перенос | 3D-поворот | Определение контура | Доп. информация |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | -| ❌ | ❌ | ❌ | - |
## 1. Режимы
### 1.1. Распознавание (Detect)
Обнаруживает пятна с указанными параметрами.
### 1.2. Проверка (Check)
Не реализовано
### 1.3. Извлечение (Extract)
Не реализовано

## 2. XML-описание
### 2.1. Общие параметры
*  __Name__ (string, must be set) уникальное имя признака
*  __Type__ (must be "Blob") тип признака
*  __Weight__ (default: 1) вес признака
*  __Probability__ (double, default: 0.75) допустимая точность распознавания, не используется.
*  __Contour__ (bool, default: true) Не используется для данного признака
### 2.2. Особые параметры
*  __minThreshold__ (int, default: 10) Нижний порог насыщенности между пятнами.
*  __maxThreshold__ (int, default: 200) Верхний порог насыщенности между пятнами. 
*  __blobColor__ (int, default: 0) Может быть 0 или 255. 0 - для темных пятен, 255 - для светлых.
*  __minArea__ (int, default: 1500) Минимальный размер пятна.
*  __minCircularity__ (double, default: 0.1) Минимальный порог гладкости контура.
*  __minConvexity__ (double, default: 0.87) Минимальный порог "рваности" контура.
*  __minInertiaRatio__ (double, default: 0.01) Минимальный порог "размытости" пятна.

Хорошее описание параметров приведено [в этой статье](https://www.learnopencv.com/blob-detection-using-opencv-python-c/), ниже приведен рисунок из неё.
<img src="https://www.learnopencv.com/wp-content/uploads/2015/02/BlobTest.jpg">


### 2.3. Пример
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="MyBlobAttribute" Type="Blob" minThreshold="54" maxThreshold="125" blobColor="0" minArea="1500" minCircularity="0.03" minConvexity="0.64" minInertiaRatio="0.00"/>
    
</AttributeLib>

<SimpleObjectBase> 
    
    <SimpleObject Name="BlobPingui" ID="80">                   
        <Attribute Type="Detect">MyBlobAttribute</Attribute>        
    </SimpleObject>    
    
</SimpleObjectBase>
```
![blob attribute examples](images/ExamplesAttributes/Blob.png)
### 2.4. Утилита определения параметров
 - Для подборки лучших параметров на онлайн видео рекомендуется воспользоваться приложенной к пакету [утилитой](blob_params_collector)



