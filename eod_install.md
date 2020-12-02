# Установка пакета Extended Object Detection

0. Данное руководство подразумевает, что у вас уже имеется установленный ROS и создано для него рабочее окружение, если нет, то воспользуйтесь [этим](http://wiki.ros.org/noetic/Installation) и [этим](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) гайдами. 

1. Клонируйте данный репозиторий в свое рабочее окружение
```bash
cd ~/catkin_ws/src # путь к вашему рабочему окружению
git clone https://github.com/Extended-Object-Detection-ROS/extended_object_detection.git
```

2. Выполните сборку проекта
2.a. Если вы пользуетесь catkin_make, то перейдите в корневую папку рабочего окружения и выполните команду сборки
```bash
cd ~/catkin_ws # путь к вашему рабочему окружению
catkin_make
```
2.b Если вы пользуетесь catkin tools, то из любой поддиректории вашего рабочего окружения выполните команду
```bash
catkin build extended_object_detection
```

3. После сборки выполните команду
```bash
source ~/catkin_ws/devel/setup.bash # опять же, следите чтобы корректно был указан путь до вашего рабочего окружения
```
