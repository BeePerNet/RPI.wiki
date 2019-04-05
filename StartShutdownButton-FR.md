/boot/config.txt
```
gpio=4=op,dl  
dtoverlay=gpio-shutdown,gpio_pin=22  
dtparam=i2c_arm=on
```

Le DS3231 est pour l'exemple. Pour l'utiliser, ajoutez
```
dtoverlay=i2c-rtc,ds3231
```

![StarShutdown_bb](https://user-images.githubusercontent.com/46988275/55600223-1fc83180-5729-11e9-822a-c749a4cb5ae6.png)
