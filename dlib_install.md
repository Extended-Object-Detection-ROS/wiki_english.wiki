Библиотека [dlib](http://dlib.net/) предоставляет внушительный функционал для обработки изображений, в первую очередь обучаемыми подходами. В данном пакете доступен следующи её функционал:
 - Признак идентификации лиц [FaceDlib](FaceDlibAttribute)

# Установка
__1. Выберете папку куда будет скачена библиотека__

```bash
cd
mkdir Lib
cd Lib
```
__2. Скачайте библиотеку с github__

```bash
git clone https://github.com/davisking/dlib
```
__3. Укажите пакету, чтобы используется dlib__

В файле CMakeLists.txt пакета extended_object_detection замените строчку 
```cmake
set(DLib OFF)
```
на
```cmake
set(DLib ON)
```
А в строчке 
```cmake
add_subdirectory(/home/anton/Lib/dlib dlib_build)
```
Проверьте корректность пути. Он должен совпадать с путем в который был выбран в пункте 1.

__4. Пересоберите проект__
```bash
cd catkin_ws
catkin_make
```
или
```bash
cd catkin_ws
catkin build extended_object_detection
```


