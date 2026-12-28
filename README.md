# Aerokai

**Ses uygulamaları için istatistik ve yönetim botu.**

### [aerokai.com](https://www.aerokai.com)

Aerokai, Discord ve Micup gibi ses uygulamalarındaki sunucular için bir bot, bir yönetim paneli ve herkese açık bir sunucu listesidir. Ses aktivitesini ölçer, davetleri ödüllendirir, yeni üyeleri karşılar ve sunucuyu korur.

Bu depo sitenin tanıtımıdır: ne sunduğunu ve nasıl tasarlandığını anlatır. Kaynak kod burada yer almaz.

---

## Bağlantılar

| Sayfa | Türkçe | English | Deutsch |
|---|---|---|---|
| Ana sayfa | [tr](https://www.aerokai.com/tr) | [en](https://www.aerokai.com/en) | [de](https://www.aerokai.com/de) |
| Sunucu listesi | [tr](https://www.aerokai.com/tr/servers) | [en](https://www.aerokai.com/en/servers) | [de](https://www.aerokai.com/de/servers) |
| Canlı ses sıralaması | [tr](https://www.aerokai.com/tr/toplist) | [en](https://www.aerokai.com/en/toplist) | [de](https://www.aerokai.com/de/toplist) |
| Etkinlik takvimi | [tr](https://www.aerokai.com/tr/events) | [en](https://www.aerokai.com/en/events) | [de](https://www.aerokai.com/de/events) |
| Giriş | [tr](https://www.aerokai.com/tr/login) | [en](https://www.aerokai.com/en/login) | [de](https://www.aerokai.com/de/login) |

[Botu Discord'a ekle](https://www.aerokai.com/invite) · [Destek sunucusu](https://www.aerokai.com/join-support) · [Kullanım koşulları](https://www.aerokai.com/tr/terms-of-service) · [Gizlilik politikası](https://www.aerokai.com/tr/privacy-policy)

---

## Neler yapar?

- **Ses istatistikleri ve sıralamalar:** Ses kanallarındaki aktiviteyi günlük, haftalık, aylık ve yıllık grafiklerle gösterir; en aktif üyeleri ve kanalları sıralar.
- **Davet ödülleri:** Belirlenen davet sayısına ulaşan üyeye rolü otomatik verir. Roller kalıcı olabilir ya da kademe kademe ilerleyen bir rütbe zinciri kurabilir.
- **Karşılama ve otomatik roller:** Yeni üyeyi özel bir mesajla karşılar; katılışta, isme, sunucu etiketine veya özel duruma göre rol verir.
- **Otomatik moderasyon:** Davet bağlantılarını, spam'i ve yasaklı kelimeleri filtreler; baskınlara ve izinsiz botlara karşı korur.
- **Etkinlikler:** Etkinlik panelden oluşturulur, Discord ile eşitlenir ve herkese açık takvimde görünür.
- **Sunucu listesi ve değerlendirmeler:** Topluluklar açıklama, dil ve kategoriyle listelenir; üyeler puan verip yorum yazar.

---

## Sayfa sayfa site

### Ana sayfa
İlk ekran yalnızca girişe ayrılmıştır: logo, tek cümlelik vaat ve iki düğme, pencerenin tam ortasında. Aşağı inildikçe sırasıyla şunlar gelir:

1. **Canlı ses sıralaması:** Seste en çok üyesi olan 10 sunucu. Sayılar sayfa açıkken kendiliğinden değişir.
2. **Aerokai neler yapar?** Farklı boylarda altı kart. Ses kartında gerçek sunucuların o anki sayıları çubuk olarak yükselir.
3. **Nasıl başlanır?** Üç adım.
4. **Sık sorulan sorular:** Yanıtlar açık gelir, her birinin yanında arayüzden bir çizim bulunur.

### Sunucu listesi
Arama, dil ve kategori süzgeçleri ile dört sıralama: son öne çıkan, çevrimiçi, ses, üyeler. Her kartta sunucunun afişi, simgesi, açıklaması, kategorileri, puanı ve canlı sayıları yer alır.

### Sunucu sayfası
Sunucunun kimliği ve rozetleri, zaman içinde ses aktivitesi, en aktif kanallar, kategori dağılımı, 7 günlük özet, geçmiş etkinlikler ve üye değerlendirmeleri.

### Canlı ses sıralaması
Dört ölçüte göre sıralama: seste, aktif mikrofon, yayında, kamera açık.

### Etkinlik takvimi
Ay, hafta ve liste görünümleri. Saatler ziyaretçinin kendi saat diliminde gösterilir.

### Yönetim paneli
| Bölüm | İçindekiler |
|---|---|
| Genel | Genel bakış, ses analizi, sıralamalar, aktivitem |
| Moderasyon | Kayıtlar, geçmiş, otomatik moderasyon, kayıt ayarları |
| Sunucu yönetimi | Sunucu listesi, etkinlikler, davet ödülleri, karşılama mesajları, otomatik roller, geçici odalar |
| Yönetim | Bot ayarları, koruma, yetkiler |

---

## Tasarım

### Fikir
Arayüz geri çekilir, sayılar ve topluluklar öne çıkar. Yüzeyler karanlık bir zeminin üstünde duran saydam cam gibidir. Renkler logodaki tavus kuşundan gelir: yeşilden turkuaza, mordan pembeye.

### İpek arka plan
Sayfaların arkasında üst üste binen ipek katmanlar yavaşça akar.

- Fareye doğru bükülür ve çevresinde aydınlanır.
- Tıklanan yerden dışarı bir ışık halkası yayılır.
- Yazıların arkasında kendini kısar, böylece metin her zaman okunur.
- Zorlanan cihazda çözünürlüğünü kendiliğinden düşürür. Ekran kartı desteği yoksa yerini aynı renklerde sabit bir geçişe bırakır.

### Renkler

| Rol | Değer |
|---|---|
| Zemin | `#0B0C0F` |
| Ana renk, turkuaz | `#00D1D1` |
| Canlı ve çevrimiçi, yeşil | `#00D26A` |
| Öne çıkarma, macenta | `#D10069` |
| Puan ve kamera, altın | `#FCD53F` |
| Yayın, turuncu | `#FF9A3C` |
| Başlık yazısı | `#F5F5F7` |
| Gövde yazısı | `#E3E3E8` |
| İkincil yazı | `#AEAEB5` |

İpek katmanlar aynı renklerin ışık olarak bir ton daha parlak hâllerini kullanır: `#00E075` → `#00CCF2` → `#5740FF` → `#FA1A8F`.

Renk her yerde aynı anlama gelir. Ses turkuaz, mikrofon yeşil, kamera altın, yayın turuncudur; grafikte de, sıralamada da, sekmede de.

### Cam

| Katman | Nasıl |
|---|---|
| Kart | %6,5 beyaz, bulanıklık yok |
| Menü, pencere, açılır liste | Koyu cam, 28 piksel bulanıklık, %180 doygunluk |
| Kenar | %10 beyaz ince çizgi ve üstte ince bir ışık |
| Köşe | Kartlarda 24 piksel; düğme ve sekmelerde tam yuvarlak |

Sistemde "saydamlığı azalt" açıksa bütün katmanlar opaklaşır.

### Yazı
Apple cihazlarda San Francisco, diğerlerinde Inter. Büyük başlıklar sıkı ve kalın, metin geniş aralıklıdır. Değişen sayılar eşit genişlikte rakamlarla yazılır, bu yüzden sıçramaz.

### Hareket
Hareket süs için değil, bir şey anlatmak içindir.

- **Ses çubukları** sunucu kalabalıklaştıkça yükselir ve hızlanır.
- **Mikrofon** nefes alır, **çevrimiçi noktası** halka yayar, **kamera** kayıt ışığı gibi yanıp söner, **yayın** yukarı kayar. Sıfır olan ölçü hareketsizdir.
- **Sayılar** değişince yenisi kayarak gelir.
- **Rol etiketleri** panelde sunucunun üstüne gelince simgenin altından açılır.
- Ekran dışındaki hiçbir şey çizilmez ve oynatılmaz.

### Rozetler

| Rozet | Renk | Anlamı |
|---|---|---|
| Onaylı | Mavi | Aerokai ekibinin onayladığı sunucu |
| VIP | Altın | VIP sunucu |
| Aktif | Yeşil | Şu anda seste en az 10 kişi var |
| Yeni | Mor | Aerokai'ye son 30 günde katıldı |

Dördü de aynı mühür biçimindedir; onları renk ve içteki işaret ayırır.

### Erişilebilirlik
- İkincil yazılarda bile en az 4,5:1 kontrast hedeflenir.
- Her denetim klavyeyle kullanılır ve görünür bir odak halkası taşır.
- "Hareketi azalt" ayarında arayüz animasyonları durur.
- Telefonda dokunma alanları büyür, küçük simgeler sabit kalır.

---

## Sık sorulan sorular

**Aerokai ücretsiz mi?**
Evet. Botu eklemek, paneli kullanmak ve sunucuyu listelemek ücretsizdir.

**Sunucumu nasıl eklerim?**
"Discord'a ekle" düğmesiyle sunucunu seç ve izinleri onayla. Ardından siteye giriş yapıp panelden özellikleri aç.

**Bir sunucu listede nasıl yükselir?**
Üyeleri onu öne çıkardıkça. Her üye aynı sunucuyu 2 saatte bir öne çıkarabilir.

**Verilerimi silebilir miyim?**
Evet. Kullanıcı ayarlarında hakkında tutulan kayıtların özeti görünür; kategori kategori ya da hepsi birden silinebilir.

**Hangi diller var?**
Türkçe, İngilizce ve Almanca. Bot da bu üç dilde yanıt verir.

---

<sub>Aerokai bağımsız bir hizmettir. Discord Inc. ile bir bağlantısı yoktur ve Discord Inc. tarafından desteklenmemektedir. Tavus kuşu simgesi Microsoft Fluent Emoji setindendir (MIT).</sub>
