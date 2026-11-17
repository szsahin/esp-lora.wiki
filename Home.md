# esp-lora Wiki

ESP mikroişlemcileri ile LoRa çalışmalarının dokümantasyonu.

## Sayfalar
- [[Donanım|Donanim]] – kullanılan kartlar, LoRa modülleri, pin bağlantıları
- [[Geliştirme Ortamı|Gelistirme-Ortami]] – ESP-IDF / PlatformIO / Arduino kurulumu
- [[Kod Yükleme|Kod-Yukleme]] – kodları Linux / Windows'ta kendin derleyip kartlara yükleme ve seri çıktıyı izleme
- [[LoRa Parametreleri|LoRa-Parametreleri]] – frekans, SF, BW, CR, güç ayarları ve yasal sınırlar
- [[Testler ve Ölçümler|Testler-ve-Olcumler]] – menzil, RSSI/SNR, enerji tüketimi sonuçları

## Durum (17.11.2026)
- İki düğüm (A alıcı, B verici) NodeMCU v3 + Ra-02, 433 MHz — çalışıyor.
- B'de NEO-6M GPS (3.3 V); konum her 5 sn'de LoRa ile A'ya gidiyor, `gps-izle` ile izleniyor — ilk dış mekân testi yapıldı.

## Hedefler
- Menzil testi (RSSI/SNR/kayıp vs. mesafe, SF karşılaştırması)
- Çift yönlü haberleşme (ping-pong)

## Kod
Kaynak kodlar repo içinde `firmware/` klasöründedir. Güncel firmware: `firmware/platformio/gps-lora`. Araçlar: `tools/` (`gps_monitor.py`, `dual_monitor.py`).
