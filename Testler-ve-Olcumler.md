# Testler ve Ölçümler

| Tarih | Konum/Mesafe | SF/BW | TX gücü | RSSI | SNR | Paket kaybı | Not |
|-------|--------------|-------|---------|------|-----|-------------|-----|
| 2026-11-17 | Masa, aynı PC | SF9 / 125 kHz, CR4/7, 434.0 MHz | 10 dBm | ≈ −60 dBm | 10.5…12.2 dB | 0/5 (%0) | `gps-lora` (fe09e15). B → A, 20 baytlık GPS paketi. İç mekân: GPS verisi + UTC geldi, fix yok |
| 2026-11-17 | **Dış mekân**: B powerbank ile dışarıda, A PC'de (bina içi). B, A'dan ~35–50 m uzaklaştı (iyi fix'lere göre) | SF9 / 125 kHz, CR4/7, 434.0 MHz | 10 dBm | −56 … −124 dBm | +14.5 … −6.2 dB | 149 paket, tespit edilen kayıp 0 | `gps-lora` (fe09e15), 16:18–16:31 (~13 dk). İlk fix ~3 dk; iyi fix 7 uydu / HDOP 1.3. B 4 kez yeniden başladı (USB→powerbank geçişi / powerbank kesintisi). Kayıt: `docs/olcumler/2026-11-17-gps-lora-dis-mekan.csv` |
| 2026-11-16 | Masa, aynı PC (kısa mesafe) | SF9 / 125 kHz, CR4/7, 434.0 MHz | 10 dBm | −76…−78 dBm | 10.0…13.0 dB | 0/8 (%0) | `lora-test` (f0fd3fa). A→B tek yön. RegVersion 0x12 her iki düğümde, DIO0 kesmesi OK, airtime 170 ms, f_err ≈ −860 Hz |

## 2026-11-17 dış mekân testi — notlar

- **Bağlantı:** En zayıf paket −124.2 dBm / SNR −6.2 dB ile bile alındı (SF9 hassasiyet sınırına yakın). Yürüme sırasında RSSI genellikle −105…−118 dBm; A bina içinde olduğu için duvar kaybı büyük.
- **GPS doğruluğu:** İlk fix'ler 3–5 uydu, HDOP 6–21 ile geldi; bu konumlar onlarca metre hatalıydı. 6–7 uydu ve HDOP 1.3'e çıkınca konum tutarlı hale geldi. Bina girişinde sinyal kaybında NEO-6M birkaç saniye "uydu 0, HDOP 25.5" ile 250 m'ye kadar sapan tahmini konum verdi.
- **Sonuç / alınan önlem:** `gps-izle` artık mesafeyi yalnızca uydu ≥ 5 ve HDOP ≤ 3.0 olan fix'lerde hesaplıyor; referans `--ref` ile verilebiliyor veya ilk 5 iyi fix'in ortalaması (commit 9524221).
- **Kayıt:** Bu test `gps-izle`'nin ilk sürümüyle alındı; CSV'deki `dist_m` sütunu güvenilir değil.

## Sıradaki ölçümler

- Menzil testi: A'nın konumunu `--ref` ile ver, B'yi kademeli uzaklaştır; RSSI/SNR/kayıp kaydı, gerekirse SF10–SF12.
- Çift yönlü ping-pong (RTT, iki yönlü kayıp).
