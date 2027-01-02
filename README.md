[![Aerokai: sesli sohbet edecek arkadaşları ve toplulukları bul](gorseller/kapak.jpg)](https://www.aerokai.com)

<div align="center">

### Sesli sohbet edecek arkadaşları ve toplulukları bul

Şu anda hangi sunucuda kaç kişi konuşuyor, canlı gör ve katıl.<br>
Sunucun varsa Aerokai botuyla sesini ölç, yönet ve listede yüksel.

</div>

<p align="center">
  <a href="https://www.aerokai.com"><img src="gorseller/dugme/siteye-git.svg" height="38" alt="Siteye git"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/servers"><img src="gorseller/dugme/sunuculari-kesfet.svg" height="38" alt="Sunucuları keşfet"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/toplist"><img src="gorseller/dugme/canli-siralama.svg" height="38" alt="Canlı sıralama"></a>&nbsp;
  <a href="https://www.aerokai.com/invite"><img src="gorseller/dugme/botu-ekle.svg" height="38" alt="Botu ekle"></a>
</p>

Aerokai, Discord ve Micup gibi ses uygulamalarındaki toplulukları bir araya getirir. Sohbet arayanlar için canlı bir sunucu listesi, sunucu sahipleri için bir bot ve yönetim panelidir.

> Bu depo sitenin tanıtımıdır, kaynak kod burada yer almaz. Görsellerdeki sunucular ve sayılar örnektir.

[![Aerokai ana sayfası](gorseller/ana-sayfa.jpg)](https://www.aerokai.com)

---

## Sohbet arayanlar için

Üç adımda sohbete katılırsın: **listeye bak, sana uyanı seç, katıl.**

### Şu an nerede konuşuluyor?
Sıralama, seste en çok üyesi olan sunucuları gösterir. Sayılar sayfa açıkken kendiliğinden değişir, ses çubukları kalabalıkla birlikte hızlanır.

[![Canlı ses sıralaması](gorseller/ses-siralamasi.jpg)](gorseller/ses-siralamasi.jpg)

Dört ölçüt vardır: **seste**, **aktif mikrofon**, **yayında** ve **kamera açık**. Böylece yalnızca kalabalık olanı değil, gerçekten konuşulan sunucuyu bulursun.

### Kendine uyan topluluğu bul
Sunucu adında arama yapabilir, dil ve kategori seçebilirsin: oyun, sohbet, müzik, eğitim, yazılım ve daha fazlası. Her kartta açıklama, puan, çevrimiçi ve sesteki üye sayısı yer alır. "Katıl" düğmesi seni doğrudan sunucuya götürür.

[![Sunucu listesi](gorseller/sunucular.jpg)](gorseller/sunucular.jpg)

### Girmeden önce tanı
Sunucu sayfası, topluluğun ne zaman hareketlendiğini gösterir: gün içindeki ses grafiği, en aktif kanallar, kategori dağılımı, geçmiş etkinlikler ve üyelerin yorumları.

[![Sunucu sayfası](gorseller/sunucu-sayfasi.jpg)](gorseller/sunucu-sayfasi.jpg)

### Birlikte bir şey yap
Oyun geceleri, film akşamları, turnuvalar ve sohbet buluşmaları tek takvimdedir. Ay, hafta ve liste görünümü vardır; saatler kendi saat dilimine göre yazılır.

[![Etkinlik takvimi](gorseller/etkinlikler.jpg)](gorseller/etkinlikler.jpg)

---

## Sunucu sahipleri için

Botu ekle, panele gir, istediğin özelliği aç. Komut ezberlemek gerekmez.

[![Aerokai neler yapar](gorseller/ozellikler.jpg)](gorseller/ozellikler.jpg)

<picture>
  <source media="(max-width: 600px)" srcset="gorseller/kart/ozellikler-telefon.webp">
  <img src="gorseller/kart/ozellikler.webp" width="100%" alt="Ses istatistikleri, davet ödülleri, karşılama, otomatik roller, otomatik moderasyon, koruma, geçici odalar, etkinlikler ve sunucu listesi">
</picture>

### Yönetim paneli
Sunucular solda, bölümler yanlarında, ayarlar ortada. Hangi rol neyi görebiliyorsa panel yalnız onu gösterir.

[![Yönetim paneli](gorseller/panel.jpg)](gorseller/panel.jpg)

**Ses analizi:** Sunucunun nabzı tek ekranda. Beş çizgi: seste, mikrofonu açık, kamerası açık, yayında ve AFK.

[![Ses analizi](gorseller/panel-ses-analizi.jpg)](gorseller/panel-ses-analizi.jpg)

**Sıralamalar:** Yazı puanı, ses puanı, davet ve oyun süresine göre en aktif üyeler.

[![Üye sıralaması](gorseller/panel-siralama.jpg)](gorseller/panel-siralama.jpg)

<picture>
  <source media="(max-width: 600px)" srcset="gorseller/kart/panel-telefon.webp">
  <img src="gorseller/kart/panel.webp" width="100%" alt="Panelin bölümleri: Genel, Moderasyon, Sunucu yönetimi, Yönetim">
</picture>

---

## Telefonda

Aynı site, tek elle kullanılacak biçimde. Dokunma alanları büyür, sekmeler iki satıra iner, takvim günleri noktalara dönüşür.

[![Telefon görünümü](gorseller/telefon.jpg)](gorseller/telefon.jpg)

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

[![Renkler, rozetler ve yazı](gorseller/tasarim-dili.jpg)](gorseller/tasarim-dili.jpg)

Yazılarda başlık `#F5F5F7`, gövde `#E3E3E8`, ikincil metin `#AEAEB5` kullanılır.

İpek katmanlar aynı renklerin ışık olarak bir ton daha parlak hâllerini kullanır: `#00E075` → `#00CCF2` → `#5740FF` → `#FA1A8F`.

Renk her yerde aynı anlama gelir. Ses turkuaz, mikrofon yeşil, kamera altın, yayın turuncudur; grafikte de, sıralamada da, sekmede de.

### Cam

<picture>
  <source media="(max-width: 600px)" srcset="gorseller/kart/cam-telefon.webp">
  <img src="gorseller/kart/cam.webp" width="100%" alt="Kart: %6,5 beyaz. Menü, pencere ve liste: koyu cam, 28 piksel bulanıklık, %180 doygunluk. Kenar: %10 beyaz ince çizgi. Köşe: kartlarda 24 piksel, düğmelerde tam yuvarlak.">
</picture>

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

<picture>
  <source media="(max-width: 600px)" srcset="gorseller/kart/rozetler-telefon.webp">
  <img src="gorseller/kart/rozetler.webp" width="100%" alt="Onaylı: Aerokai ekibinin onayladığı sunucu. VIP: VIP sunucu. Aktif: şu anda seste en az 10 kişi var. Yeni: son 30 günde katıldı.">
</picture>

Dördü de aynı mühür biçimindedir; onları renk ve içteki işaret ayırır.

### Erişilebilirlik
- İkincil yazılarda bile en az 4,5:1 kontrast hedeflenir.
- Her denetim klavyeyle kullanılır ve görünür bir odak halkası taşır.
- "Hareketi azalt" ayarında arayüz animasyonları durur.
- Telefonda dokunma alanları büyür, küçük simgeler sabit kalır.

---

## Sık sorulan sorular

[![Sık sorulan sorular](gorseller/sorular.jpg)](gorseller/sorular.jpg)

**Aerokai ile nasıl sohbet arkadaşı bulurum?**
Canlı sıralamadan ya da sunucu listesinden ilgi alanına uyan bir topluluk seç, "Katıl"a bas ve ses kanalına gir. Aerokai kişileri eşleştirmez; seni konuşulan topluluklara götürür.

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

## Bağlantılar

<p align="center">
  <a href="https://www.aerokai.com/tr"><img src="gorseller/dugme/turkce.svg" height="38" alt="Türkçe"></a>&nbsp;
  <a href="https://www.aerokai.com/en"><img src="gorseller/dugme/english.svg" height="38" alt="English"></a>&nbsp;
  <a href="https://www.aerokai.com/de"><img src="gorseller/dugme/deutsch.svg" height="38" alt="Deutsch"></a>
</p>

<p align="center">
  <a href="https://www.aerokai.com/tr/servers"><img src="gorseller/dugme/sunucu-listesi.svg" height="38" alt="Sunucu listesi"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/toplist"><img src="gorseller/dugme/ses-siralamasi.svg" height="38" alt="Ses sıralaması"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/events"><img src="gorseller/dugme/etkinlik-takvimi.svg" height="38" alt="Etkinlik takvimi"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/login"><img src="gorseller/dugme/giris-yap.svg" height="38" alt="Giriş yap"></a>
</p>

<p align="center">
  <a href="https://www.aerokai.com/invite"><img src="gorseller/dugme/botu-ekle.svg" height="38" alt="Botu ekle"></a>&nbsp;
  <a href="https://www.aerokai.com/join-support"><img src="gorseller/dugme/destek-sunucusu.svg" height="38" alt="Destek sunucusu"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/terms-of-service"><img src="gorseller/dugme/kullanim-kosullari.svg" height="38" alt="Kullanım koşulları"></a>&nbsp;
  <a href="https://www.aerokai.com/tr/privacy-policy"><img src="gorseller/dugme/gizlilik.svg" height="38" alt="Gizlilik"></a>
</p>

---

<sub>Aerokai bağımsız bir hizmettir. Discord Inc. ile bir bağlantısı yoktur ve Discord Inc. tarafından desteklenmemektedir. Tavus kuşu simgesi Microsoft Fluent Emoji setindendir (MIT).</sub>
