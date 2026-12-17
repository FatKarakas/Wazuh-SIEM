# Bulgular

## F-01 — Windows Agent bağlantısı doğrulandı

- **Kategori:** SIEM uç nokta kaydı / telemetri toplama
- **Kanıt:** Wazuh Dashboard üzerinde Windows agent durumu `Active` olarak görüntülenmiştir.
- **Sonuç:** Uç nokta Wazuh Manager'a başarıyla bağlanmıştır.
- **Değerlendirme:** Laboratuvar yapılandırma adımı başarıyla tamamlanmıştır.

## F-02 — Başarısız Windows oturum açma olayları toplandı

- **Kategori:** Kimlik doğrulama izleme
- **Olay:** Windows Security Event ID `4625`
- **Kanıt:** Kaynak raporda Wazuh Events görünümünde Event ID `4625` olayları gösterilmiştir.
- **Sonuç:** Başarısız oturum açma etkinliği agent tarafından iletilmiş ve Wazuh üzerinde görüntülenmiştir.
- **Değerlendirme:** Laboratuvar ortamında olay toplama başarıyla gerçekleştirilmiştir.

## F-03 — Başarısız oturum açma için Wazuh alert oluşturdu

- **Rule ID:** `60122`
- **Level:** `5`
- **Açıklama:** `Logon Failure - Unknown user or bad password`
- **Filtrelenmiş görünüm:** Kaynak raporda 6 eşleşme (hit) kaydedilmiştir.
- **Değerlendirme:** Yerleşik kural, gözlemlenen başarısız oturum açma olayları için alert üretmiştir.

## Kaynak rapordaki sayısal farklılık

Genel dashboard görünümünde 498 toplam olay ve 5 kimlik doğrulama hatası kaydedilmiştir. Filtrelenmiş Rule `60122` görünümünde ise 6 eşleşme bulunmaktadır. Rapor bu farkı açıklamamaktadır. Bu depoda değerlerin aynı filtre veya zaman aralığını temsil ettiği varsayılmamıştır.

## Savunma Önerileri

- Uzaktan erişimi yalnızca onaylı ağlar ve kullanıcılarla sınırlandırın.
- Desteklenen sistemlerde MFA kullanın.
- Uygun eşik ve zaman aralıklarıyla tekrarlanan başarısız girişler için alert oluşturun.
- SIEM üzerinde başarısız oturum açma olaylarını kaynak adres ve hesap adlarıyla ilişkilendirin.
- Alert seviyelerini ve olay müdahale prosedürlerini düzenli olarak gözden geçirin.
