# Wazuh SIEM: Windows Brute-Force Tespit Laboratuvarı

Bu Blue Team laboratuvarı, Wazuh'ın kayıtlı bir Windows uç noktasından güvenlik olaylarını nasıl topladığını ve başarısız oturum açma etkinliklerini nasıl görünür hâle getirdiğini gösterir.

> **Kapsam:** Bu dokümantasyon, çalışma için kullanılan sistemlerde kontrollü bir laboratuvar simülasyonunu anlatır. Herhangi bir herkese açık veya üçüncü taraf sistem üzerinde test yapıldığını ifade etmez.

## Projenin Amaçları

- Ubuntu Linux üzerinde Wazuh sunucu bileşenlerini kurmak.
- Wazuh Agent kullanarak Windows 11 uç noktasını sisteme dâhil etmek (enrollment).
- Laboratuvar ortamında kontrollü başarısız Remote Desktop Protocol (RDP) oturum açma denemeleri oluşturmak.
- Windows Security Event ID `4625` olaylarının toplandığını doğrulamak.
- Oluşan Wazuh alert kayıtlarını ve bunları destekleyen dashboard/log kanıtlarını incelemek.

## Laboratuvar Mimarisi

| Bileşen | Görevi | Paylaşılan dokümandaki durum |
|---|---|---|
| Ubuntu Linux | Wazuh Manager, Indexer ve Dashboard | Laboratuvar IP adresi gizlendi |
| Windows 11 | Wazuh Agent yüklü izlenen uç nokta | Bilgisayar adı ve IP adresi gizlendi |
| Wazuh | SIEM ve alert platformu | `4.14.10` |

Orijinal raporda Wazuh sürümü `4.14.10` olarak belirtilmiştir. Özel laboratuvar IP adresleri, uç nokta bilgisayar adı ve kimlik belirleyebilecek dashboard alanları bu herkese açık kopyadan çıkarılmıştır.

## Kullanılan Araçlar ve Teknolojiler

- Wazuh Manager, Indexer ve Dashboard
- Windows için Wazuh Agent
- Ubuntu Linux
- Windows 11 Security Event Log
- Remote Desktop Protocol (RDP)
- MITRE ATT&CK teknik referansı: `T1110` (Brute Force)

## Uygulama Metodolojisi

1. Ubuntu laboratuvar sunucusuna Wazuh sunucu bileşenlerini kurmak.
2. Wazuh Manager ve Dashboard servislerini başlatmak ve etkinleştirmek.
3. Windows 11 laboratuvar uç noktasına Wazuh Agent kurmak ve Manager ile eşleştirmek.
4. Uç noktanın Wazuh Dashboard üzerinde **Active** durumunda olduğunu doğrulamak.
5. Kontrollü laboratuvar ortamında tekrarlanan başarısız RDP kimlik doğrulama denemeleri oluşturmak.
6. Windows Security Event ID `4625` olaylarını Wazuh üzerinden incelemek.
7. Eşleşen Wazuh alert kaydını ve sunucu tarafındaki alert log dosyasını kontrol etmek.

Bu depo yalnızca tamamlanmış çalışmayı belgeler. Harici sistemleri hedef almaya yönelik talimat içermez.

## Bulgular

- Windows uç noktası Wazuh Dashboard üzerinde **Active** olarak görüntülenmiştir.
- Test sırasında Windows Security Event ID `4625` (başarısız oturum açma) olayları oluşmuştur.
- Wazuh, olayı Rule ID `60122`, Level `5` altında **“Logon Failure - Unknown user or bad password”** açıklamasıyla göstermiştir.
- Kaynak raporda bir dashboard görünümünde **498 toplam olay ve 5 kimlik doğrulama hatası** kaydedilmiştir.
- Filtrelenmiş Rule `60122` görünümünde **6 eşleşme (hit)** yer almaktadır. Kaynak rapor bu iki dashboard sayısı arasındaki farkı açıklamadığından değerler değiştirilmeden ayrı gözlemler olarak korunmuştur.
- Ubuntu alert log dosyasında PAM session ve sudo ile ilgili kayıtlar dâhil başka sistem olayları da görülmüştür.

## Ekran Görüntüleri

`screenshots/` klasöründe seçilmiş dashboard kanıtları bulunmaktadır. Herkese açık paylaşım için bilgisayar adları, laboratuvar IP bilgileri ve kimlik belirleyebilecek dashboard alanları bulanıklaştırılmıştır. Kaynak rapordaki terminal ekran görüntüsü, ayrıntılı ham log çıktıları içerdiğinden daha kapsamlı bir inceleme yapılmadan yayımlanmamıştır.

## Güvenlik Önerileri

- RDP erişimini güvenilir ağlarla sınırlandırın ve doğrudan genel internete açmayın.
- Güçlü ve benzersiz parolalar kullanın; desteklenen yerlerde çok faktörlü kimlik doğrulamayı (MFA) etkinleştirin.
- Tekrarlanan başarısız oturum açma girişimlerini izleyin; kaynak, hesap ve zaman aralığı bilgileriyle ilişkilendirin.
- False positive oranını azaltmak için alert eşiklerini gözden geçirin ve kuralları ihtiyaca göre ayarlayın.
- Log kayıtlarını laboratuvarın veya kurumun onaylı saklama politikasına göre muhafaza edin.

## Sınırlılıklar

- Rapor, üretim ortamı değerlendirmesini değil, laboratuvar simülasyonunu belgelemektedir.
- Kaynak raporda yerleşik Wazuh Rule `60122` belirtilmiştir; özel bir detection rule yazıldığı iddia edilmemektedir.
- Toplam olay sayısı ile filtrelenmiş olay sayısı arasındaki farkı bağımsız olarak doğrulamak için kaynak raporda yeterli ayrıntı bulunmamaktadır.
- Her brute-force modelinin tespit edildiği veya kurulumun üretim ortamına hazır olduğu iddia edilmemektedir.

## Sorumluluk Reddi

Bu proje eğitim ve savunma odaklı güvenlik portföyü amacıyla paylaşılmaktadır. Açıklanan tüm işlemler kontrollü laboratuvar ortamında gerçekleştirilmiştir. Sahibi olmadığınız veya açıkça test izni almadığınız sistemlerde test yapmayın.
