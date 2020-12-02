# SpaceIn 
Проверяет, что обрамляющий прямоугольник первого объекта полностью лежит внутри прямоугольника второго. 

## 1. XML-описание
### 1.1. Общие параметры
 - __Name__ (string, must be set) Уникальное имя отношения.
 - __Type__ (string, must be SpaceIn) Тип отношения.
### 1.2. Особые параметры
 - Отсутсвуют.

### 1.3. Пример
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="HaarFace" Type="HaarCascade" Cascade="cascades/mallick_haarcascade_frontalface_default.xml"/>
    
    <Attribute Name="CnnPerson" Type="Dnn" framework="tensorflow" weights="ssd_mobilenet_v1_coco_2017_11_17/frozen_inference_graph.pb" config="ssd_mobilenet_v1_coco_2017_11_17/config.pbtxt" labels="ssd_mobilenet_v1_coco_2017_11_17/mscoco_label_map.pbtxt" inputWidth="300" inputHeight="300" Probability="0.5" obj_id="1"/> 
    
</AttributeLib>

<SimpleObjectBase> 
    
    <SimpleObject Name="Face" ID="10">              
        <Attribute Type="Detect">HaarFace</Attribute>            
    </SimpleObject>
    
    <SimpleObject Name="CnnPerson" ID="67">              
        <Attribute Type="Detect">CnnPerson</Attribute>        
    </SimpleObject>    
    
</SimpleObjectBase>


<RelationLib>    
    
    <RelationShip Type="SpaceIn" Name="in"/>
    
</RelationLib>


<ComplexObjectBase>
    
    <ComplexObject ID="10" Name="FacedPerson">
        <SimpleObject Class="CnnPerson" InnerName="Person"/>
        <SimpleObject Class="Face" InnerName="Face"/>
        
        <Relation Obj1="Face" Obj2="Person" Relationship="in"/>                
    </ComplexObject>
    
</ComplexObjectBase>

```
![SpaceIn example](images/ExamplesRelations/SpaceIn.png "SpaceIn relation")

Сложный объект сопоставляет лица и фигуры на изображении по принципу положения лица в прямоугольнике фигуры.