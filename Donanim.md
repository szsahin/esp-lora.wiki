# Donanım

## Kartlar

| Düğüm | Kart | MCU | USB-seri | LoRa modülü | MAC | PC portu (by-path) |
|-------|------|-----|----------|-------------|-----|--------------------|
| A | NodeMCU v3 (LoLin) | ESP8266EX, 4 MB flash | CH340 (1a86:7523) | Ai-Thinker Ra-02 (SX1278, 433 MHz) | 8c:aa:b5:16:4e:78 | `pci-0000:0b:00.0-usb-0:2:1.0-port0` |
| B | NodeMCU v3 (LoLin) | ESP8266EX, 4 MB flash | CH340 (1a86:7523) | Ai-Thinker Ra-02 (SX1278, 433 MHz) | c8:2b:96:1b:b5:cb | `pci-0000:00:1a.0-usb-0:1.1:1.0-port0` |

- **A = alıcı**, **B = verici**. Harici GPS modülü verici olan **B**'ye takılır, A'da GPS yok.
- Kartları fiziksel olarak ayırt etmek için kart üstü mavi LED (GPIO2 / D4) kullanılır: açılışta **A tek**, **B çift** yanıp söner; çalışırken B her gönderimde 2 kısa, A her alınan pakette 1 uzun yanar (güncel firmware `gps-lora`'da B'nin deseni fix durumunu da gösterir; ayrıntı: `firmware/platformio/gps-lora/README.md`). NodeMCU'nun ikinci LED'i D0'da olduğu ve D0 Ra-02 RST'ye bağlı olduğu için kullanılmaz.
- Kartlar PC'ye USB ile bağlı. `ttyUSB0/1` numaraları takıp çıkarmada yer değiştirebilir; yükleme ve izleme `/dev/serial/by-path/...` ile yapılır.

## Bağlantı çizimi

[![NodeMCU v3 ↔ Ra-02 + GPS bağlantı çizimi](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/raw/branch/main/hardware/nodemcu-v3-ra02-wiring.png)](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/src/branch/main/hardware/nodemcu-v3-ra02-wiring.svg)

*Çizim: [`hardware/nodemcu-v3-ra02-wiring.svg`](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/src/branch/main/hardware/nodemcu-v3-ra02-wiring.svg) · üretici script: [`tools/wiring_diagram.py`](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/src/branch/main/tools/wiring_diagram.py)*

## Ra-02 ↔ NodeMCU v3 (her iki düğüm)

| Ra-02 pini (no) | NodeMCU pini | ESP8266 GPIO | Görev | Not |
|-----------------|--------------|--------------|-------|-----|
| 3.3V (3) | 3V3 | — | Besleme | **Sadece 3.3 V.** 5V / Vin'e bağlama, modül yanar. |
| GND (2) | GND | — | Toprak | |
| SCK (12) | D5 | GPIO14 | SPI saat (HSPI) | Donanım SPI |
| MISO (13) | D6 | GPIO12 | SPI veri (modül → ESP) | |
| MOSI (14) | D7 | GPIO13 | SPI veri (ESP → modül) | |
| NSS (15) | D8 | GPIO15 | SPI chip select | GPIO15 açılışta LOW olmalı (kartta pull-down var) |
| RESET (4) | **D0** | GPIO16 | Modül reset | Boot pini değil. *(eski bağlantı D3/GPIO0 idi, bkz. aşağı)* |
| DIO0 (5) | **D2** | GPIO4 | TX done / RX done kesmesi | |
| DIO1–DIO5 | — | — | Kullanılmıyor | |
| ANT (1, IPEX) | — | — | Anten | **433 MHz anten takılmadan yayın yapma.** |

## GPS ↔ NodeMCU v3 (yalnızca verici)

Modül: **NEO-6M**, harici aktif anten (u.FL). 17.11.2026'da donanımda doğrulandı: NMEA veri akışı checksum hatasız, dış mekânda 7 uydu / HDOP 1.3 ile fix.


| GPS pini | NodeMCU pini | ESP8266 GPIO | Not |
|----------|--------------|--------------|-----|
| VCC | 3V3 | — | **3.3 V ile besle.** Bu modülün 3.3 V'ta çalıştığı doğrulandı; her NEO-6M kartında 5V regülatörü olmayabilir → Vin (5V) KULLANMA |
| GND | GND | — | |
| TX | **D1** | GPIO5 | `SoftwareSerial` RX, 9600 baud (NEO-6M varsayılanı) |
| RX | — | — | Bağlı değil (GPS yapılandırması gerekirse D4'e bağlanabilir) |

> ⚠ GPS TX'i NodeMCU'nun **RX (GPIO3)** pinine bağlama. O pin USB-seri çip (CH340) ile paylaşılıyor; kart PC'ye bağlıyken yükleme ve seri izleme bozulur.

Boşta kalan pinler: D3 (GPIO0), RX/TX (USB seri), A0. D4 (GPIO2) kart LED'i olarak kullanılıyor. Alıcıda (A) D1 de boş.

```
  NodeMCU v3                 Ra-02 (SX1278)
  ----------                 --------------
  3V3  ------------------->  3.3V
  GND  ------------------->  GND
  D5 (GPIO14) ------------>  SCK
  D6 (GPIO12) <------------  MISO
  D7 (GPIO13) ------------>  MOSI
  D8 (GPIO15) ------------>  NSS
  D0 (GPIO16) ------------>  RESET
  D2 (GPIO4)  <------------  DIO0
                             ANT --> 433 MHz anten (IPEX)

  (sadece verici)            GPS
  3V3      --------------->  VCC
  GND  ------------------->  GND
  D1 (GPIO5)  <------------  TX
```

## Yazılımdaki karşılığı

```cpp
#include <RadioLib.h>
#include <SoftwareSerial.h>

// Module(cs, irq = DIO0, rst, gpio = DIO1)
SX1278 radio = new Module(15 /*D8*/, 4 /*D2*/, 16 /*D0*/, RADIOLIB_NC);

// Sadece verici: GPS TX -> D1 (GPIO5)
SoftwareSerial gpsSerial(5 /*rx = D1*/, -1 /*tx kullanılmıyor*/);
```

SPI pinleri (D5/D6/D7) ESP8266 donanım SPI'ı olduğu için kodda ayrıca belirtilmez.

## Neden RST D3'te değil?

İlk bağlantı listesinde (`gmini-piout.md`) RST **D3 (GPIO0)**'a bağlanmıştı. GPIO0 ESP8266'nın boot modu pinidir: açılışta LOW olursa kart programı çalıştırmaz, yükleme moduna girer. SX1278 de güç geldiğinde RESET pinini ~10 ms LOW tutar. İkisi birlikte enerjilendiğinde kart aralıklı olarak açılmayabilir. Bu yüzden RST **D0 (GPIO16)**'ya taşındı. DIO0 o listedeki gibi **D2**'de bırakıldı.

## Dikkat edilecekler

- **Besleme:** Ra-02 TX sırasında yaklaşık 120 mA çeker (20 dBm). Modülün yanına 10–100 µF kondansatör eklemek TX anındaki düşüşleri azaltır.
- **Lojik seviye:** ESP8266, SX1278 ve GPS çıkışı 3.3 V; seviye dönüştürücü gerekmez.
- **Mekanik:** Ra-02 pad aralığı 2.0 mm, breadboard'a doğrudan oturmaz.
- **Anten:** Anten takılı değilken TX yapmak PA'ya zarar verebilir. Anten 433 MHz için olmalı.
- **GPS beslemesi:** 3V3 (NodeMCU regülatörü ~800 mA; ESP + Ra-02 + GPS toplamı ~200 mA altında).
- **GPS:** İlk konum (cold start) açık havada 1–5 dk sürebilir; iç mekânda fix alınamadı (yalnızca saat geldi). Sinyal kaybında NEO-6M birkaç saniye tahmini (hatalı) konum verir — HDOP > 3 veya uydu < 5 olan konumlara güvenme.
- **Powerbank:** B dışarıda powerbank ile çalıştı. Bazı powerbank'lar düşük akımda kapanır/kesilir; ilk testte B birkaç kez yeniden başladı.
- **Masa testi:** İki düğüm aynı PC'de; aralarında en az 1 m bırak ve düşük güç kullan (bkz. [[LoRa Parametreleri|LoRa-Parametreleri]]).

## Kablolama kontrolü

Ping-pong'dan önce her düğümde SX1278 `RegVersion` (0x42) okunur; **0x12** dönmesi SPI kablolarının doğru olduğunu gösterir. 0x00 veya 0xFF dönüyorsa SCK/MISO/MOSI/NSS veya besleme kontrol edilmeli. Vericide ayrıca GPS'ten NMEA cümlelerinin (`$GPGGA`, `$GPRMC`…) geldiği kontrol edilir.
