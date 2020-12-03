# Installing the Zbar library
[Zbar](http://zbar.sourceforge.net/) library for barcode and QR code recognition. To work with QR codes, it is recommended to use the [QrZbar](QrZbarDetector) attribute rather than [Qr](QrDetector), which uses the OpenCV recognition implementation.

## 1. Install
Install Zbar by command
```bash
sudo apt-get install libzbar-dev libzbar0
```

## 2. Troubleshooting