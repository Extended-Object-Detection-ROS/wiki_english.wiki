# Установка библиотеки Zbar
[Zbar](http://zbar.sourceforge.net/) библиотека для распознавания штрих-кодов и QR-кодов. Для работы с QR-кодами рекомендуется пользоваться признаком [QrZbar](QrZbarDetector) нежели [Qr](QrDetector), который использует OpenCV-реализацию распознавания. 

## 1. Установка
Установите Zbar командой
```bash
sudo apt-get install libzbar-dev libzbar0
```

## 2. Проблемы