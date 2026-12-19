# My Projects

**Furkan Yurtsever** · Gömülü sistemler, IoT ve masaüstü yazılımları

Bu seçkide sensör verisinin mikrodenetleyiciden web paneline aktarılmasından Windows cihaz günlüklerine kadar beş proje var. [Technofray uygulamalarını incele](https://github.com/furkanyrtsvr/Technofray).

| Proje | Amaç | Bağlantı |
| --- | --- | --- |
| [SFT Health](./01-sft-health/) | Solunum basıncı, nabız ve ortam verileri için BLE bağlantılı prototip. | [Kaynak kodu](https://github.com/furkanyrtsvr/SFT_Healt) |
| [Smart Home IoT](./02-smart-home/) | ESP32 ve Kotlin ile uzaktan cihaz kontrolü. | [Kaynak kodu](https://github.com/furkanyrtsvr/Smart_Home_IoT_Project_Esp32_Kotlin) |
| [TM4C123G](./03-tm4c123g/) | Tiva C LaunchPad için Windows geliştirme ortamı ve RGB LED örneği. | [Kaynak kodu](https://github.com/furkanyrtsvr/TM4C123G) |
| [ChargeTrail](./04-chargetrail/) | Windows üzerinde cihaz kullanım süresi ve şarj testleri için günlük. | [Kaynak kodu](https://github.com/furkanyrtsvr/ChargeTrail) |
| [Google Extensions](./05-google-extensions/) | Elektronik tasarım ve GitHub için dört Chrome eklentisi. | [Kaynak kodu](https://github.com/furkanyrtsvr/google-extensions) |

## Kaynakları bilgisayara alma

Herkese açık kaynak depoları her proje klasörünün **src** dizinine Git alt modülü olarak bağlanır. Kodları da indirmek için aşağıdaki komutu kullan.

~~~bash
git clone --recurse-submodules https://github.com/furkanyrtsvr/My-Projects.git
~~~

Ana depoyu önceden indirdiysen depo dizininde `git submodule update --init --recursive` komutunu çalıştır. Her alt modül belirli bir commit'e bağlıdır. En son değişiklikler için ilgili projenin kaynak bağlantısını izle.
