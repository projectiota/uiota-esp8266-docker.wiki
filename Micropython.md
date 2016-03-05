## Build
```diff
drasko@Lenin:~/micropython/esp8266$ git diff
diff --git a/esp8266/Makefile b/esp8266/Makefile
index 7db5a76..d2c79b3 100644
--- a/esp8266/Makefile
+++ b/esp8266/Makefile
@@ -9,7 +9,8 @@ include ../py/py.mk
 MAKE_FROZEN = ../tools/make-frozen.py
 
 SCRIPTDIR = scripts
-PORT = /dev/ttyACM0
+#PORT = /dev/ttyACM0
+PORT = /dev/ttyUSB0
 BAUD = 115200
 CROSS_COMPILE = xtensa-lx106-elf-
 ESP_SDK = $(shell $(CC) -print-sysroot)/usr
diff --git a/esp8266/esp8266.ld b/esp8266/esp8266.ld
index e2f1b80..3d84b92 100644
--- a/esp8266/esp8266.ld
+++ b/esp8266/esp8266.ld
@@ -47,6 +47,8 @@ _memmap_cacheattr_wt_allvalid = 0x22222112;
 _memmap_cacheattr_bp_allvalid = 0x22222222;
 PROVIDE(_memmap_cacheattr_reset = _memmap_cacheattr_wb_trapnull);
 
+PROVIDE(rcons = 0x3fffd0f0);
+
 SECTIONS
 {
 
drasko@Lenin:~/micropython/esp8266$ 
```

## Flash
```
make deploy
```

## Usage
https://learn.adafruit.com/building-and-running-micropython-on-the-esp8266/micropython-usage

http://micropython.org/resources/docs/en/latest/esp8266/library/esp.html

```python
esp.wifi_mode(esp.AP_MODE)
```