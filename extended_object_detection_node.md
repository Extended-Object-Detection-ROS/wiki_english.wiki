# extended_object_detection_node
Основной узел пакета, предоставляющий ROS интерфейс.

## 1. ROS-интерфейс
### 1.1. Подписки (топики)
 - _camera/image_raw_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Входное RGB-изображение.
 - _camera/info_ ([sensor_msgs/CameraInfo](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)) Параметры RGB-камеры.
 - _depth/image_raw_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Входная карта глубины, подписка создается только если параметр _subscribeDepth_ выставлен в true.
 - _depth/info_ ([sensor_msgs/CameraInfo](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)) Параметры камеры глубины, подписка создается только если параметр _subscribeDepth_ выставлен в true.
### 1.2. Публикации (топики)
 - _~simple_objects_ ([object_and_scene_detection/SimpleObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#7-simpleobjectarray)) Информация о распознанных простых объектах.
 - _~complex_objects_ ([object_and_scene_detection/ComplexObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#8-complexobjectarray)) Информация о распознанных сложных объектах.
 - _~detected_image_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Изображение с результатами распознавания. Публикуется только если параметр _publishImage_ выставлен в true.
 - _~simple_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Маркеры распознанных объектов для визуализации в rviz. Публикуются только если параметр _publishMarkers_ выставлен в true.
### 1.3. Сервисы
 - _~set_simple_objects_ ([extended_object_detection/SetSimpleObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setsimpleobjects)) Позволяет по ходу работы узла убирать\добавлять простые объекты из списка распознаваемых. 
 - _~set_complex_objects_ ([extended_object_detection/SetSimpleObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setsimpleobjects)) Позволяет по ходу работы узла убирать\добавлять сложные объекты из списка распознаваемых. 
### 1.4. Параметры
 - _~objectBasePath_ (string, default: none) **Обязан быть указан**. Путь к XML-файлу базы объектов (конфигурационный файл).
 - _~screenOutput_ (bool, default: true) Если выставлен в true, то изображение с результатами распознавания будет демонстрироваться в отдельном окне.
 - _~publishImage_ (bool, default: true) Если выставлен в true, то изображение с результами распознавания будет публиковаться в топик _~detected_image_.
 - _~videoProcessUpdateRate_ (double, default: 10) Желаемая скорость обработки поступающих изображений в герцах.
 - _~subscribeDepth_ (bool, default: false) Если выставлен в true, то узел осуществит подписку на топики камеры глубины, изображения с которых можно передавать в признаки.
 - _~publishMarkers_ (bool, default: false) Если выставлен а true, то узел будет публиковать MarkerArray для визуализации в rviz.
 - _~visualizationTypes_ (list of strings, default: ["arrows", "rects", "axis", "main_text", "extracted_info", "contour"]) Типы маркеров, для добавления в топик _~simple_objects_markers_. Подробнее о типах читайте ниже.
 - _~maxContourPoints_ (int, defualt: 10) Если не равен -1, то контуры, с количеством точек,  первышающим данный параметр не будут добавляться в сообщения, публикуемые узлом.
 - _~selectedOnStartSimple_ (list of ints, default: empty) Если пуст, то все простые объекты, указанные в базе, будут распознаваться. Если первый элемент -1, то ни один не будет распознаваться, иначе только простые объекты с указанными идентификаторами будут распознаваться. 
 - _~selectedOnStartComplex_ (list of ints, default: empty) Если пуст, то все сложные объекты, указанные в базе, будут распознаваться. Если первый элемент -1, то ни один не будет распознаваться, иначе только сложные объекты с указанными идентификаторами будут распознаваться. 

## 2. Визуализация
### 2.1. Изображение
Распознавание простых объектов:
![detection simple objects](images/MainNode/ExampleDetectedImage.png "detection simple objects")
Для распознаных простых объектов на изображении доступна следующая информация:
1. Обрамляющий прямоугольник
2. Текстовая информация (сверху вниз)
 - ID объекта в базе, имя объекта в базе и суммарный коэффициент уверенности, указанный в квадратных скобках
 - Список признаков, данного объекта, включающий: режим признака ("+" - распознавание, "-" - проверка - [см. раздел Распознавание простых объектов](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/simpleobject_detection)), имя признака, коэффициент уверенности признака в квадратных скобках, численная дополнительно извлекаемая информация в фигурных скобках*, текстовая дополнительно извлекаемая информация в круглых скобках*.
3. Контур объекта, если хоть один из признаков поддерживает его извлечение.

Все элементы при этом зеленого цвета.

\* \- только для тех признаков, что предоставляют такую информацию.

Распознавание простых объектов с включенным [трекингом](Tracking):
![detection simple objects tracking](images/MainNode/ExampleDetectedImageTracking.png "detection simple objects tracking")

Доступна следующая информация:
 - При использовании трекинга в текст объекта после коэффициента уверенности добавляется в круглых скобках идентификатор трека.
 - Когда объект распознается при помощи трекера, а не детектора, то цвет всех элементов меняется с зеленого на желтый. В момент потери объекта становится красным.
 - Добавляется линия, указывающая историю перемещения данного объекта.
 - В случае распознавания трекером не указываются признаки в режиме детектирования. Вместо них указан тип трекера и его коэффициент уверенности.

При распознавании сложных объектов:
![detection complex objects](images/MainNode/ExampleDetectedComplex.png "detection complex objects")

Доступна следующая информация:
1. Обрамляющий прямоугольник сложного объекта (может совпадать с одним из простых объектов)
2. Основной текст сложного объекта, его ID и имя, помещенные над рамкой сложного объекта
3. Для каждого простого объекта: 
  - Его обрамляющий прямоугольник
  - Внутреннее имя простого объекта в сложном (см. раздел [сложные объекты](complexobject_detection)) и собственное имя простого объекта

Все элементы при этом имеют цвет циан (cyan). Все элементы сложных объектов рисуются поверх простых.

### 2.2. Маркеры rviz
Типы маркеров для отрисовки можно настроить параметром _visualization_types_.
 - _arrows_ - отрисовывает перенос в виде стрелки из фрейма камеры в центр обрамляющего прямоугольника объекта.
 - _rects_ - отрисовывает обрамляющий прямоугольник в трехмерных координатах.
 - _axis_ - в центре обрамляющего прямоугольника отрисовывает оси, указывающие поворот объекта.
 - _main_text_ - помещает основую информацию об объекте над обрамляющим прямоугольником. Содержит идентификатор, имя и коэффициент уверенности.
 - _extracted_info_ - Между основным текстом и обрамляющим прямоугольником помещает дополнительную информацию, например идентификаторы ArUco маркеров, лейблы нейронных сетей, информацию из QR кодов.
 - _contour_ - Рисует контур объекта, если таковой имеется и не превышает по количеству точек _maxContourPoints_.

![rviz markers with point cloud](images/MainNode/ExampleRviz1.png)
![rviz markers with point cloud](images/MainNode/ExampleRviz2.png)

Простые объекты также отрисовываются зеленым цветом, когда работает трекер то цвет меняется на желтый и красный соотвественно. Сложные объекты также рисуются цианом (cyan).

![rviz markers with point cloud](images/MainNode/ExampleRviz3.png)

При этом, для сложных объектов общая рамка рисуется более толстой линией. Для простых объектов, которые являются частью сложного, справедливы все настройки _visualization_types_. Для самого сложного объекта имеют смысл только _main_text_ и _rects_.