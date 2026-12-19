[← Proje listesi](../README.md)

# SFT Health

**Solunum basıncı, nabız ve ortam verileri için BLE bağlantılı prototip.**

[Kaynak kodu](./src/)

nRF52840 üzerinde çalışan Zephyr tabanlı V17 yazılımı sensörleri okur. Web paneli Bluetooth üzerinden verileri alır, ölçümleri görüntüler ve kişi bazında kayıtları yönetir.

[Mikrodenetleyici yazılımı](./src/01-Mikroislemci) sensörleri, OLED ekranı, enkoderi ve saat modülünü yönetir. [Web paneli](./src/02-Web-Sitesi) ölçüm ve nefes egzersizi ekranlarını içerir. Proje bir mühendislik prototipidir.
