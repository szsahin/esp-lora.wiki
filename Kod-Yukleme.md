# Kod Yükleme (Linux ve Windows)

Bu sayfada `firmware/platformio/` altındaki projeleri (ör. `lora-test`) **Hermes olmadan**, kendi bilgisayarından NodeMCU v3 kartlara nasıl derleyip yükleyeceğin ve seri çıktıyı nasıl izleyeceğin anlatılıyor.

Kısaca: **PlatformIO kur → repoyu indir → kartı USB'ye tak → `pio run -e node_x -t upload` → `pio device monitor`.**

---

## 0. Bilinmesi gerekenler

| Konu | Değer |
|------|-------|
| Kart | NodeMCU v3 (ESP8266, USB-seri çip CH340) |
| Araç | PlatformIO Core (CLI) — kütüphane ve kart paketlerini kendisi indirir |
| Projeler | `firmware/platformio/gps-lora/` (**güncel**: GPS + LoRa), `lora-test/` (radyo testi), `gps-test/` (GPS testi) — her projenin kendi `platformio.ini` dosyası var |
| Ortamlar | `node_a` = **A, alıcı**   ·   `node_b` = **B, verici** |
| Seri hız | 115200 baud |

**Hangi kart A, hangisi B?** Kartın kimliği MAC adresidir. Yükleme sırasında ekranda `MAC: ...` satırı çıkar:

| Düğüm | MAC |
|-------|-----|
| A (alıcı) | `8c:aa:b5:16:4e:78` |
| B (verici) | `c8:2b:96:1b:b5:cb` |

Yükleme sonrası kart üstü mavi LED de rolü gösterir: açılışta **A tek**, **B çift** yanıp söner (bkz. [[Donanım|Donanim]]).
`node_a` kodunu yanlışlıkla B kartına yüklersen roller yer değiştirir; donanıma zarar gelmez, doğru kodu tekrar yüklemen yeterli.

---

## 1. Linux

### 1.1 Gerekenler

- `python3` (3.8+) ve `git` — çoğu dağıtımda kurulu gelir.
  - Manjaro/Arch: `sudo pacman -S --needed python git`
  - Debian/Ubuntu: `sudo apt install python3 python3-venv git`
- CH340 sürücüsü çekirdekte hazır (`ch341` modülü), ayrıca kurulmaz.

### 1.2 Seri port izni (bir kere)

Kartı takınca `/dev/ttyUSB0` gibi bir port çıkar; normal kullanıcı varsayılan olarak buna yazamaz. Bir udev kuralı ekle:

```bash
echo 'SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", MODE="0666"' \
  | sudo tee /etc/udev/rules.d/99-ch340.rules
sudo udevadm control --reload && sudo udevadm trigger
```

Sonra kartı çıkarıp tak. (Alternatif: kullanıcıyı `uucp` (Arch/Manjaro) veya `dialout` (Debian/Ubuntu) grubuna ekleyip **oturumu tamamen kapatıp açmak / yeniden başlatmak**.)

### 1.3 PlatformIO kurulumu (bir kere)

Resmî kurulum betiği, PlatformIO'yu `~/.platformio/penv` altına kurar (sudo gerekmez):

```bash
curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
python3 get-platformio.py

# pio komutunu PATH'e ekle
mkdir -p ~/.local/bin
ln -sf ~/.platformio/penv/bin/pio ~/.local/bin/pio
pio --version
```

> `~/.local/bin` PATH'te değilse `~/.bashrc` içine `export PATH=$PATH:$HOME/.local/bin` ekle.

### 1.4 Repoyu indir (bir kere)

```bash
git clone https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora.git
cd esp-lora
```

Repo private olduğu için kullanıcı adı ve şifre sorar (Gitea hesabın; 2FA açıksa şifre yerine Gitea **Ayarlar → Uygulamalar** sayfasından oluşturduğun access token).
Sonraki güncellemeler için: `git pull`

### 1.5 Portları bul

```bash
pio device list
ls -l /dev/serial/by-path/
```

`platformio.ini` içindeki portlar bu bilgisayara göre `/dev/serial/by-path/...` olarak yazılı. **Farklı bilgisayarda / farklı USB yuvasında** bu yollar değişir; o zaman portu komutta ver (`--upload-port`, `-p`), aşağıya bak.

### 1.6 Derle ve yükle

Aşağıdaki örnekler `lora-test` içindir; güncel firmware için klasörü `gps-lora` yap (komutlar aynı).

```bash
cd firmware/platformio/lora-test

pio run                                   # sadece derle (ilk seferde araçları indirir, birkaç dakika sürer)
pio run -e node_a -t upload               # A kartına (alıcı)
pio run -e node_b -t upload               # B kartına (verici)

# Port farklıysa:
pio run -e node_a -t upload --upload-port /dev/ttyUSB0
```

Başarılı yüklemede sonda `Hash of data verified.` ve `[SUCCESS]` görürsün. `MAC:` satırını yukarıdaki tabloyla karşılaştır.

### 1.7 Seri çıktıyı izle

Tek kart:

```bash
pio device monitor -e node_a              # ini'deki port
pio device monitor -p /dev/ttyUSB0 -b 115200
```

Çıkmak için **Ctrl+C**.

İki kart birden (repo kökünden):

```bash
~/.platformio/penv/bin/python tools/dual_monitor.py                       # varsayılan by-path portları
~/.platformio/penv/bin/python tools/dual_monitor.py --a /dev/ttyUSB0 --b /dev/ttyUSB1
~/.platformio/penv/bin/python tools/dual_monitor.py 60 --reset            # 60 sn, başta iki kartı resetle
```

---

## 2. Windows (10 / 11)

### 2.1 Gerekenler

1. **Python 3** — <https://www.python.org/downloads/>
   Kurulumun ilk ekranında **"Add python.exe to PATH"** kutusunu işaretle.
2. **Git for Windows** — <https://git-scm.com/download/win> (varsayılan seçeneklerle kur).
   Git kurmak istemezsen repoyu Gitea sayfasından ZIP olarak da indirebilirsin (2.4).
3. **CH340 sürücüsü** — Windows çoğu zaman kendisi kurar. Kartı takınca **Aygıt Yöneticisi → Bağlantı noktaları (COM ve LPT)** altında `USB-SERIAL CH340 (COMx)` görünmüyorsa üreticinin sürücüsünü kur: <https://www.wch-ic.com/downloads/CH341SER_EXE.html>

### 2.2 PlatformIO kurulumu (bir kere)

**PowerShell** aç (Başlat → "PowerShell"):

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py -OutFile get-platformio.py
py get-platformio.py
```

PlatformIO `%USERPROFILE%\.platformio\penv\Scripts\` altına kurulur. `pio` komutunu kullanabilmek için:

- **Kalıcı:** Windows'ta "Ortam değişkenleri" → kullanıcı `Path` değişkenine `%USERPROFILE%\.platformio\penv\Scripts\` ekle, PowerShell'i kapatıp aç.
- **Sadece o pencere için:**
  ```powershell
  $env:Path = "$env:USERPROFILE\.platformio\penv\Scripts;$env:Path"
  ```

Kontrol: `pio --version`

> **Alternatif (grafik arayüz):** [VS Code](https://code.visualstudio.com/) kur, Eklentiler'den **PlatformIO IDE**'yi ekle. `firmware/platformio/lora-test` klasörünü aç; alt çubuktaki ortam seçiciden `env:node_a` / `env:node_b` seç, **→ (Upload)** ve **🔌 (Serial Monitor)** düğmelerini kullan. Port farklıysa `platformio.ini` içindeki `upload_port` / `monitor_port` satırlarını `COMx` yap.

### 2.3 Repoyu indir — git ile

```powershell
cd $env:USERPROFILE\Documents
git clone https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora.git
cd esp-lora
```

İlk seferde Git bir oturum açma penceresi gösterir: Gitea kullanıcı adın ve şifren (2FA varsa access token).
Sonraki güncellemeler için: `git pull`

### 2.4 Repoyu indir — git olmadan (ZIP)

[Repo sayfasında](https://tbx.ofis.cmvteknoloji.com:10443/gitea/MB/esp-lora) (giriş yapmış olarak) **Code / İndir → ZIP** ile indir ve bir klasöre çıkar. Güncellemek için tekrar indirmen gerekir.

### 2.5 COM portlarını bul

```powershell
pio device list
```

veya **Aygıt Yöneticisi → Bağlantı noktaları (COM ve LPT)** → `USB-SERIAL CH340 (COM5)` gibi.
İki kart takılıyken hangisinin hangisi olduğunu bulmak için birini çıkar, kaybolan COM o karttır. Kartı başka USB yuvasına takınca COM numarası değişebilir.

`platformio.ini` içindeki portlar Linux yolları olduğu için **Windows'ta portu her komutta ver.**

### 2.6 Derle ve yükle

Güncel firmware için klasör: `firmware\platformio\gps-lora` (komutlar aynı).

```powershell
cd firmware\platformio\lora-test

pio run                                        # sadece derle (ilk seferde birkaç dakika)
pio run -e node_a -t upload --upload-port COM5 # A kartı (alıcı)
pio run -e node_b -t upload --upload-port COM6 # B kartı (verici)
```

Sonda `Hash of data verified.` ve `[SUCCESS]` görmelisin. `MAC:` satırını 0. bölümdeki tabloyla karşılaştır.

### 2.7 Seri çıktıyı izle

Tek kart:

```powershell
pio device monitor -e node_a -p COM5
```

Çıkmak için **Ctrl+C**.

İki kart birden (repo kökünden):

```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\python.exe" tools\dual_monitor.py --a COM5 --b COM6
& "$env:USERPROFILE\.platformio\penv\Scripts\python.exe" tools\dual_monitor.py 60 --reset --a COM5 --b COM6
```

(PlatformIO'nun Python ortamında `pyserial` hazır gelir; ayrıca kurmana gerek yok.)

GPS izleme (A kartı, `gps-lora` yüklüyken):

```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\python.exe" tools\gps_monitor.py --port COM5
```

---

## 3. GPS + LoRa (`gps-lora`) — yükle, dışarı çık, izle

1. İki kartı da PC'ye tak, `firmware/platformio/gps-lora` klasöründe:
   ```bash
   pio run -e node_b -t upload     # B: verici + GPS (MAC c8:2b:96:1b:b5:cb)
   pio run -e node_a -t upload     # A: alıcı     (MAC 8c:aa:b5:16:4e:78)
   ```
2. B'yi USB'den çıkar, powerbank'a tak, dışarı götür (GPS anteni gökyüzünü görsün). Kod kartta kalır.
3. A PC'de kalır. Repo kökünde ayrı bir terminalde:
   ```bash
   ~/.platformio/penv/bin/python tools/gps_monitor.py                          # Linux (Hermes PC'sinde kısayol: gps-izle)
   ~/.platformio/penv/bin/python tools/gps_monitor.py --ref 38.342700,38.276100 # mesafe A'nın konumuna göre
   ```
   Windows: `... python.exe tools\gps_monitor.py --port COM5`
4. Ctrl+C ile çık; özet yazılır, kayıt `logs/gps-*.csv` dosyasındadır.

B'nin LED'i her 5 sn'de: **1 uzun** = fix var · **2 kısa** = fix yok (bekle) · **4 hızlı** = GPS'ten veri yok (kablo).
`gps-izle` çıktısında **zayıf** yazan satırlar (uydu < 5 veya HDOP > 3) güvenilmez konumlardır, mesafeye katılmaz.

```
16:22:43 #32    FIX 38.342611,38.276337 alt  943 m | uydu  7 HDOP  1.3 | mesafe     14 m | RSSI -110.0 dBm SNR   7.5 | UTC 13:22:43
16:24:15 #15    zayıf 38.344872,38.275087 alt  980 m | uydu  0 HDOP 25.5 | güvenilmez, mesafe yok | RSSI  -94.0 dBm SNR  12.8 | UTC 13:24:15
```

Ayrıntı (paket formatı, hata durumları): `firmware/platformio/gps-lora/README.md`.

---

## 4. Beklenen çıktı (`lora-test`)

```
[A] === Ra-02 test | rol: ALICI | 434.000 MHz SF9 BW125 CR4/7 10 dBm ===
[A] LED: kimlik deseni (tek yanip sonme)
[A] RegVersion(0x42) = 0x12 -> OK (SX1278)
[A] radio.begin OK
[A] Dinleniyor (startReceive=0)
[A] RX "PING B #0" | RSSI -75.0 dBm | SNR 13.8 dB | f_err 824 Hz | ok=1 hata=0
```

```
[B] === Ra-02 test | rol: VERICI | 434.000 MHz SF9 BW125 CR4/7 10 dBm ===
[B] RegVersion(0x42) = 0x12 -> OK (SX1278)
[B] radio.begin OK
[B] TX #0 tamam, 170 ms (DIO0 kesmesi OK)
```

Hata mesajlarının anlamı için: `firmware/platformio/lora-test/README.md`.

---

## 5. Sorun giderme

| Belirti | Çözüm |
|---------|-------|
| `could not open port ... Permission denied` (Linux) | 1.2'deki udev kuralı eklenmedi veya kart yeniden takılmadı |
| `could not open port ... Access is denied` / `PermissionError` (Windows) / `port busy` | Port başka programda açık: diğer monitörü, VS Code seri monitörünü, `dual_monitor`'ü kapat. **Bir port aynı anda tek programda açık olabilir.** |
| `Failed to connect to ESP8266: Timed out waiting for packet header` | `platformio.ini`'de `upload_speed = 460800` satırını `115200` yapıp tekrar dene. Olmazsa yükleme başlarken (`Connecting...` yazısında) kart üzerindeki **FLASH** düğmesini basılı tut. |
| Port hiç görünmüyor | Kablo sadece şarj kablosu olabilir (veri hattı yok) → başka kablo dene. Windows'ta CH340 sürücüsünü kur (2.1). |
| `MAC:` satırı beklenenden farklı | Yanlış karta yüklüyorsun; portu değiştir. |
| Monitörde anlamsız karakterler | Hız yanlış: `-b 115200`. Açılıştaki ilk birkaç bozuk karakter normaldir (ESP8266 açılış mesajı 74880 baud). |
| `RegVersion = 0x00 / 0xFF`, `DIO0 kesmesi gelmedi` | Kablolama; bkz. [[Donanım|Donanim]] ve proje README'si |
| `gps-izle`: `fix yok`, uydu 0–3 | GPS anteni gökyüzünü görmüyor; açık havada 1–5 dk bekle |
| `gps-izle`: `GPS VERİSİ YOK` / B'de 4 hızlı yanıp sönme | GPS TX → D1, 3V3, GND kablosu |
| `gps-izle`: "B yeniden başlamış" | Powerbank/kablo kesintisi |
| Windows'ta `pio` bulunamadı | 2.2'deki PATH adımı yapılmadı; ya da tam yolu kullan: `& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" ...` |

---

## 6. Bu bilgisayardaki kurulum (Hermes)

Referans için, Hermes'in kullandığı makinede:

- PlatformIO: `~/.local/share/pio-venv/bin/pio` (venv, PlatformIO 6.2.0)
- Kart paketleri: espressif8266 4.2.1, RadioLib 7.8.1 (`platformio.ini`'de sabit)
- İki kartı birlikte izleme kısayolu: `lora-izle` (= `tools/dual_monitor.py`)
- GPS izleme kısayolu: `gps-izle` (= `tools/gps_monitor.py`)
