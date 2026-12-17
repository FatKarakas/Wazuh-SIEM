# Uygulama Metodolojisi

## Laboratuvar Ortamı

- Wazuh sunucusu: Ubuntu Linux, Wazuh `4.14.10`
- İzlenen uç nokta: Wazuh Agent `4.14.10` yüklü Windows 11
- Ağ tanımlayıcıları: Herkese açık depoda gizlenmiştir.

## İş Akışı

### 1. Sunucu kurulumu
Wazuh Manager, Indexer ve Dashboard bileşenleri, resmi kurulum yöntemi kullanılarak Ubuntu laboratuvar sunucusuna kurulmuştur. Kaynak raporda aşağıdaki servis komutları yer almaktadır:

```bash
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-dashboard
sudo systemctl enable wazuh-manager
```

### 2. Uç noktanın sisteme dâhil edilmesi (enrollment)
Windows 11 laboratuvar uç noktasına Wazuh Agent kurulmuş ve Wazuh Manager ile iletişim kuracak şekilde yapılandırılmıştır. Dashboard üzerinde agent durumu `Active` olarak görüntülenmiştir.

### 3. Kontrollü kimlik doğrulama hatası simülasyonu
Windows laboratuvar uç noktasına yönelik tekrarlanan başarısız RDP oturum açma denemeleri oluşturulmuştur. Amaç, savunma amaçlı izleme için başarısız oturum açma telemetrisi üretmektir; herhangi bir hesaba erişmek değildir.

### 4. Olayların toplanması ve incelenmesi
Windows Security Event Log, başarısız oturum açma olaylarını Event ID `4625` olarak kaydetmiştir. Wazuh Agent bu olayları analiz edilmek üzere Manager bileşenine iletmiştir.

### 5. Alert doğrulaması
Dashboard üzerinde Event ID `4625` filtresi uygulanmıştır. Kaynak raporda Wazuh Rule ID `60122`, Level `5` ve aşağıdaki açıklama belirtilmiştir:

`Logon Failure - Unknown user or bad password`

Ayrıca Ubuntu üzerindeki `/var/ossec/logs/alerts/alerts.log` dosyası incelenmiştir.

## Kanıtlar ve Sayı Farkı Notu

Kaynak raporda genel dashboard görünümü için 498 toplam olay ve 5 kimlik doğrulama hatası; filtrelenmiş Rule `60122` görünümü için ise 6 eşleşme kaydedilmiştir. Kaynak materyal bu farkı açıklamadığından değerler ayrı gözlemler olarak korunmuştur.
