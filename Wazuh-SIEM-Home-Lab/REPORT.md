# Teknik Proje Raporu

## Proje
Wazuh SIEM Kurulumu ve Brute-Force Alert Tespiti

## Özet
Ubuntu Linux üzerine Wazuh sunucusu kurulmuş ve Wazuh Agent kullanılarak Windows 11 uç noktası sisteme dâhil edilmiştir. Kontrollü RDP kimlik doğrulama hatası simülasyonu sonucunda Windows Security Event ID `4625` kayıtları oluşmuştur. Wazuh, başarısız oturum açma etkinliğini yerleşik Rule `60122`, Level `5` ile görüntülemiştir.

## Ortam
- Wazuh sunucu bileşenleri: Manager, Indexer ve Dashboard
- Sunucu işletim sistemi: Ubuntu Linux
- Uç nokta işletim sistemi: Windows 11 Home Single Language
- Wazuh sürümü: `4.14.10`
- Agent sürümü: `4.14.10`
- Bilgisayar adı ve özel IP adresleri: Bu herkese açık sürümde gizlenmiştir.

## İşlem Özeti
1. Ubuntu üzerine Wazuh sunucu bileşenlerini kurmak.
2. Wazuh Manager ve Dashboard servislerini başlatmak ve etkinleştirmek.
3. Windows Agent'ı kurmak ve Manager ile eşleştirmek.
4. Uç noktanın Dashboard üzerinde `Active` olduğunu doğrulamak.
5. Laboratuvar ortamında kontrollü başarısız RDP oturum açma denemeleri oluşturmak.
6. Event ID `4625` olayını ve ilgili Wazuh alert kaydını incelemek.
7. `/var/ossec/logs/alerts/alerts.log` dosyasını kontrol etmek.

## Sonuçlar
- Agent kaydı: Başarılı.
- Olay toplama: Event ID `4625` Wazuh üzerinde görüntülenmiştir.
- Alert: Rule `60122`, Level `5`, “Logon Failure - Unknown user or bad password”.
- Dashboard gözlemleri: Genel görünümde 498 toplam olay ve 5 kimlik doğrulama hatası; filtrelenmiş Rule `60122` görünümünde 6 eşleşme.
- Kaynak rapor iki sayı arasındaki farkı açıklamamaktadır.

## Sonuç ve Değerlendirme
Bu laboratuvar çalışması, Wazuh'ın kayıtlı bir Windows uç noktasından başarısız oturum açma olaylarını topladığını ve yerleşik kuralını kullanarak alert ürettiğini göstermiştir. Çalışma; uç nokta kaydı, SIEM olay toplama ve kimlik doğrulama izleme konularında temel bir Blue Team uygulamasıdır.

## Kanıtlar
Seçilmiş ve hassas bilgilerden arındırılmış dashboard ekran görüntüleri `screenshots/` klasöründedir.

## Paylaşım Notu
Bu herkese açık rapordan özel laboratuvar IP adresleri ve uç nokta tanımlayıcıları çıkarılmıştır. Ham terminal ekran görüntüsü ayrıntılı log çıktısı içerdiği için eklenmemiştir. Orijinal raporun özel bir kopyasının saklanması önerilir.
