# TCP Socket ile JSON Tabanlı İstemci-Sunucu Haberleşmesi ve Wireshark Analizi

Ad Soyad: Eren Özer
Öğrenci No: 2322120076

## Laboratuvar Özeti
Bu çalışmada Python `socket` ve `json` modülleri kullanılarak `127.0.0.1` (localhost) adresi ve `12345` portu üzerinden çalışan bir TCP sunucu (`server.py`) 
ve istemci (`client.py`) uygulaması geliştirilmiştir. İstemci, sunucuya JSON formatında çarpma (`multiply`) ve çıkarma (`subtract`) istekleri göndermiş; 
sunucu işlemi hesaplayıp sonucu istemciye geri döndürmüştür. Eş zamanlı olarak **Wireshark** üzerinde loopback trafiği (`tcp.port == 12345`) dinlenerek bağlantı kurulumu, 
veri aktarımı ve bağlantı sonlandırma paketleri incelenmiştir.
