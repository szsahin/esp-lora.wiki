# Geliştirme Ortamı

Şu an kullanılan zincir: **PlatformIO + Arduino çatısı (ESP8266)**. Kurulum ve yükleme adımları: [Kod Yükleme](Kod-Yukleme).

## Sürümler (16 Kasım 2026 itibarıyla, test edilmiş)

| Bileşen | Sürüm | Not |
|---------|-------|-----|
| PlatformIO Core | 6.2.0 | Linux: `~/.local/share/pio-venv/bin/pio` |
| Platform `espressif8266` | 4.2.1 | |
| Arduino ESP8266 çekirdeği | 3.1.2 (`framework-arduinoespressif8266` 3.30102.0) | |
| Xtensa derleyici | `toolchain-xtensa` 2.100300.220621 | |
| RadioLib | **7.8.1** (sabit) | `platformio.ini`: `lib_deps = jgromes/RadioLib@7.8.1` |
| esptool (ayrı, isteğe bağlı) | 5.6.0 | Linux: `~/.local/share/esptool-venv/bin/esptool` |
| İşletim sistemi | Manjaro Linux | Windows adımları kılavuzda var, gerçek Windows'ta denenmedi |

## PlatformIO projesi: `firmware/platformio/lora-test`

- Kart: `board = nodemcuv2` (NodeMCU v3 / LoLin, ESP8266EX, 4 MB flash, CH340 USB-seri)
- Ortamlar: `node_a` (A, alıcı) ve `node_b` (B, verici) — `-D NODE_ID=A/B -D ROLE_TX=0/1`
- Hızlar: yükleme 460800, seri monitör 115200
- Komutlar:
  - `pio run -e node_a -t upload` / `pio run -e node_b -t upload`
  - `pio device monitor -e node_a`
  - İki kartı birlikte izleme (Linux): `lora-izle` (= `tools/dual_monitor.py`)
- Port: Linux'ta `/dev/serial/by-path/...` (ttyUSB numarası değişebilir). Windows'ta `--upload-port COMx`.
- Port aynı anda tek programda açık olabilir: yüklemeden önce monitörü kapat.

## Linux port izni

- udev kuralı: `/etc/udev/rules.d/99-ch340.rules` (CH340 `1a86:7523`, MODE 0666)
- Alternatif: kullanıcıyı `uucp` grubuna eklemek (oturum yeniden açılınca/reboot sonrası etkin)

## ESP-IDF / Arduino IDE

- ESP-IDF: `firmware/esp-idf/` klasörü ileride ESP32 projeleri için ayrıldı; şu an kullanılmıyor.
- Arduino IDE: kullanılmıyor. Gerekirse "esp8266 by ESP8266 Community" 3.1.2 + RadioLib 7.8.1 ile aynı kod derlenebilir (test edilmedi).
