# Mini SIEM ve PCAP Trafik Analizi (Deney 1–6)

Bu klasör; `mini_siem.py` ve `mini_siem_deney5.py` betikleriyle yapılan ağ trafiği analizi, eşik (`THRESHOLDS`) karşılaştırmaları, Wireshark doğrulama notları ve vaka değerlendirmesini içerir.

## Kapsam
- **Deney 1–2:** Ortam hazırlığı, `--pcap` / `--interface` kullanımı ve `trafik.pcapng` analizi
- **Deney 3:** Canlı ağ arayüzü üzerinden trafik yakalama ve özet rapor
- **Deney 4:** Wireshark filtreleriyle (`http.request` vb.) alarm doğrulama
- **Deney 5:** Kayar zaman penceresi ve `THRESHOLDS` (3 ve 100) karşılaştırması
- **Deney 6:** SOC analisti vaka kaydı ve risk/müdahale değerlendirmesi

## Klasör İçeriği
- `src/`: `mini_siem.py`, `mini_siem_deney5.py`
- `logs/`: `deney1_alerts.log`, `deney2_alerts.log`, `deney3_alerts.log`, `deney5_esik3.log`, `deney5_esik100.log`
- `deney_aciklamalari_eren_ozer.txt`: Deney bazlı açıklamalar
- `Ders_Hakkinda_Gorusler.txt`: Laboratuvar geri bildirimi

## Notlar
- Deney çıktıları ve loglar `2026-12-08` tarihli oturum kayıtlarına aittir.
