# LoRa Parametreleri

Donanım: Ai-Thinker **Ra-02** (SX1278), **433 MHz** bandı. (868 MHz modül DEĞİL — EU868 kullanılmıyor.)

## Kullanılan değerler (`lora-test` ve `gps-lora` aynı radyo ayarlarını kullanır)

| Parametre | Değer | Açıklama |
|-----------|-------|----------|
| Frekans | **434.0 MHz** | TR / Avrupa SRD bandı 433.05–434.79 MHz içinde, kenarlardan uzak |
| Spreading Factor | **SF9** | SF7–SF12 arası; yüksek SF = daha uzun menzil, daha uzun airtime |
| Bandwidth | **125 kHz** | SX1278: 7.8–500 kHz |
| Coding Rate | **4/7** | 4/5 – 4/8 |
| TX gücü | **10 dBm** (10 mW, iletken) | Yasal sınır ~10 mW **ERP** — anten kazancı eklenirse gücü düşür |
| Sync word | **0x12** | Özel ağ (LoRaWAN 0x34 değil) |
| Preamble | 8 sembol | RadioLib varsayılanı |
| CRC | Açık | Hatalı paketler alıcıda "CRC hatası" olarak sayılır |
| Gönderim aralığı | 5 sn | B (verici) → A (alıcı) |
| Airtime | `lora-test` (~9 bayt metin): **170 ms** (ölçüldü) · `gps-lora` (20 bayt): **≈ 226 ms** (hesap) | Görev döngüsü: 170 / 5000 ≈ %3.4 · 226 / 5000 ≈ **%4.5** |

Kod sabitleri: `firmware/platformio/lora-test/src/main.cpp` (`FREQ_MHZ`, `BW_KHZ`, `SF`, `CR`, `SYNC_WORD`, `POWER_DBM`, `PREAMBLE`, `TX_INTERVAL_MS`).

## Yasal çerçeve (433 MHz kısa mesafe cihazları)

- Bant: **433.05–434.79 MHz** (ISM / SRD, lisanssız). Türkiye'de BTK'nın Kısa Mesafe Cihazları düzenlemesi, CEPT ERC/REC 70-03 ile uyumludur.
- Güç: en fazla **10 mW ERP** (~10 dBm). Ra-02 en çok 20 dBm basabilir → **18–20 dBm kullanma**.
- Görev döngüsü (duty cycle): 10 mW'da **≤ %10** (saatte ≤ 360 sn yayın). 1 mW (0 dBm) seviyesinde sınır yok.
- Bizim yapılandırma: %3.4 (`lora-test`) / %4.5 (`gps-lora`) → sınırın altında. SF veya paket boyu artarsa yeniden hesapla.
- (Kesin güncel değerleri BTK mevzuatından teyit etmek gerekir.)

## Parametre değişince kontrol listesi

1. Airtime'ı yeniden hesapla (SF, BW, CR, payload boyu ile; ör. Semtech LoRa Calculator).
2. `airtime / gönderim aralığı ≤ %10` olsun.
3. İki düğümde de **aynı** frekans, SF, BW, CR ve sync word olmalı — biri farklıysa paket hiç gelmez.
4. Değişikliği bu sayfaya ve "Testler ve Ölçümler" sayfasına yaz.

## Airtime hesabı (SX127x, Semtech formülü)

T_sembol = 2^SF / BW = 512 / 125 kHz = **4.096 ms** (SF9) · preamble = (8 + 4.25) × 4.096 = 50.2 ms

Yük sembolleri = 8 + ⌈(8·PL − 4·SF + 28 + 16) / (4·SF)⌉ × (CR + 4)   (açık başlık, CRC açık, LDRO kapalı)

| Paket | PL (bayt) | Yük sembolü | Airtime | 5 sn'de görev döngüsü |
|-------|-----------|-------------|---------|------------------------|
| `lora-test` "PING B #n" | 9 | 8 + 3×7 = 29 | 50.2 + 118.8 ≈ **169 ms** (ölçülen 170 ms) | %3.4 |
| `gps-lora` GPS paketi | 20 | 8 + 5×7 = 43 | 50.2 + 176.1 ≈ **226 ms** | %4.5 |

SF10'a geçilirse GPS paketi ≈ 412 ms (%8.2), SF11 ≈ 824 ms → 5 sn aralıkla %10 sınırı aşılır; aralık en az 10 sn yapılmalı.
