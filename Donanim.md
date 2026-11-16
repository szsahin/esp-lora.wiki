# Donanım

## Kartlar

| Düğüm | Kart | MCU | USB-seri | LoRa modülü | MAC | PC portu (by-path) |
|-------|------|-----|----------|-------------|-----|--------------------|
| A | NodeMCU v3 (LoLin) | ESP8266EX, 4 MB flash | CH340 (1a86:7523) | Ai-Thinker Ra-02 (SX1278, 433 MHz) | 8c:aa:b5:16:4e:78 | `pci-0000:0b:00.0-usb-0:2:1.0-port0` |
| B | NodeMCU v3 (LoLin) | ESP8266EX, 4 MB flash | CH340 (1a86:7523) | Ai-Thinker Ra-02 (SX1278, 433 MHz) | c8:2b:96:1b:b5:cb | `pci-0000:00:1a.0-usb-0:1.1:1.0-port0` |

> Kartlar PC'ye USB ile bağlı. `ttyUSB0/1` numaraları takıp çıkarmada yer değiştirebilir; yükleme ve izleme `/dev/serial/by-path/...` ile yapılır.

## Ra-02 ↔ NodeMCU v3 bağlantısı

[![NodeMCU v3 ↔ Ra-02 bağlantı çizimi](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/raw/branch/main/hardware/nodemcu-v3-ra02-wiring.png)](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/src/branch/main/hardware/nodemcu-v3-ra02-wiring.svg)

*Çizim: [`hardware/nodemcu-v3-ra02-wiring.svg`](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/src/branch/main/hardware/nodemcu-v3-ra02-wiring.svg) · üretici script: [`tools/wiring_diagram.py`](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora/src/branch/main/tools/wiring_diagram.py)*

| Ra-02 pini | NodeMCU pini | ESP8266 GPIO | Görev | Not |
|------------|--------------|--------------|-------|-----|
| 3.3V | 3V3 | — | Besleme | **Sadece 3.3 V.** 5V / VIN'e bağlama, modül yanar. |
| GND | GND | — | Toprak | Modülün GND pinlerinden en az birini bağla |
| SCK | D5 | GPIO14 | SPI saat (HSPI) | Donanım SPI |
| MISO | D6 | GPIO12 | SPI veri (modül → ESP) | |
| MOSI | D7 | GPIO13 | SPI veri (ESP → modül) | |
| NSS | D8 | GPIO15 | SPI chip select | GPIO15 açılışta LOW olmalı (kartta pull-down var). Kart boot etmezse NSS'i D2'ye (GPIO4) taşı. |
| RESET | D0 | GPIO16 | Modül reset | GPIO16 kesme desteklemez, reset için uygun |
| DIO0 | D1 | GPIO5 | TX done / RX done kesmesi | Kesme gerekir, D0'a bağlanmaz |
| DIO1 | — (bağlı değil) | — | RX timeout / CAD | İstenirse D2 (GPIO4) |
| DIO2–DIO5 | — | — | Kullanılmıyor | |
| ANT (IPEX) | — | — | Anten | **433 MHz anten takılmadan yayın yapma.** |

Boşta kalan NodeMCU pinleri: D2 (GPIO4), D3 (GPIO0), D4 (GPIO2, kart LED'i), RX/TX (seri port), A0.
D3 ve D4 boot pinleri olduğu için LoRa bağlantısında kullanılmadı.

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
  D1 (GPIO5)  <------------  DIO0
                             ANT --> 433 MHz anten (IPEX)
```

## Yazılımdaki karşılığı (RadioLib)

```cpp
#include <RadioLib.h>

// Module(cs, irq = DIO0, rst, gpio = DIO1)
SX1278 radio = new Module(15 /*D8*/, 5 /*D1*/, 16 /*D0*/, RADIOLIB_NC);
```

SPI pinleri (D5/D6/D7) ESP8266 donanım SPI'ı olduğu için kodda ayrıca belirtilmez.

## Dikkat edilecekler

- **Besleme:** Ra-02 TX sırasında yaklaşık 120 mA çeker (20 dBm). NodeMCU'nun 3V3 regülatörü yeterli; modülün yanına 10–100 µF kondansatör eklemek TX anındaki düşüşleri azaltır.
- **Lojik seviye:** ESP8266 ve SX1278 ikisi de 3.3 V, seviye dönüştürücü gerekmez.
- **Mekanik:** Ra-02 pad aralığı 2.0 mm, breadboard'a doğrudan oturmaz; adaptör kart veya lehimli kablo gerekir.
- **Anten:** Anten takılı değilken TX yapmak PA'ya zarar verebilir. Anten 433 MHz için olmalı.
- **Masa testi:** İki düğüm aynı PC'de; antenler çok yakınken alıcı doyuma girebilir. Aralarında en az 1 m bırak ve düşük güç kullan (bkz. [[LoRa Parametreleri|LoRa-Parametreleri]]).

## Kablolama kontrolü

Ping-pong'dan önce her düğümde SX1278 `RegVersion` (0x42) okunur; **0x12** dönmesi SPI kablolarının doğru olduğunu gösterir. 0x00 veya 0xFF dönüyorsa SCK/MISO/MOSI/NSS veya besleme kontrol edilmeli.
