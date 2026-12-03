# Technoscope PTP Monitor · Kullanım kılavuzu {#baslangic}

Windows 10 / 11 · by Kamil Özgen · Technoscope

![Ana ekran](../ekran/ptp-tr-acik.png)

## Ne işe yarar? {#ne}

Bu program ağdaki **PTP (IEEE 1588)** saatlerini dinler: hangi cihaz grandmaster, kaç master var, hangi domain ve profil kullanılıyor, mesajlar düzenli geliyor mu. SMPTE ST 2110, AES67 ve Dante ağlarında sahada hızlı teşhis için yapıldı.

Program **sadece dinler**. Master modunu siz açmadıkça ağa hiçbir PTP mesajı göndermez. Kurulum gerekmez.

> Program bir teşhis aracıdır, ölçüm cihazı değildir. Windows yazılım zaman damgası kullandığı için nanosaniye seviyesinde offset ölçemez. "Yakl. fark" ve "Jitter" sütunları milisaniye seviyesinde fikir verir.

## Hızlı başlangıç {#hizli}

1. Zip'i indirin, açın, exe'ye çift tıklayın. Yönetici izni sorulursa **Evet** deyin (UDP 319/320 için güvenlik duvarı kuralı).
2. **Ağ kartı** listesinden PTP ağına bağlı kartı seçin.
3. Bu bilgisayarda Dante Controller ya da Dante Virtual Soundcard açıksa **"Dante Controller … açık"** kutusunu işaretleyin.
4. **Dinlemeyi başlat**'a basın. Birkaç saniye içinde grandmaster ve cihazlar görünür.

> Windows "bilinmeyen yayıncı" uyarısı verirse: **Ek bilgi → Yine de çalıştır**.

## Ağ kartı {#kart}

- Listede bütün kablolu ve Wi-Fi kartlar IP adresleriyle görünür. VLAN'lar Windows'ta ayrı bir sanal adaptör olarak görünüyorsa onları da seçebilirsiniz.
- Program seçili kart üzerinden 224.0.1.129 (PTP), 224.0.1.130–132 (PTPv1 alt alanları) ve 224.0.0.107 (P2P) gruplarına katılır.
- Kartın altında IP, maske ve MAC adresi görünür.

## Dante ve port paylaşımı {#dante}

PTP, UDP 319 ve 320 portlarını kullanır. Dante Controller ve Dante Virtual Soundcard da bu portları açar.

- **Kutucuk işaretli:** Portlar paylaşımlı açılır; program Dante yazılımıyla birlikte çalışır.
- **Kutucuk işaretsiz:** Portlar bu programa özel açılır. Başka bir program portu kullanıyorsa program onu adıyla söyler ve kutucuğu işaretlemenizi önerir.
- Port paylaşımlı modda da açılamıyorsa başka bir program portu özel olarak tutuyordur; o programı kapatın.

## Özet ve tablo {#tablo}

**Özet kutusu** her domain için BMCA'ya göre en iyi master'ı gösterir: olası profil, grandmaster kimliği ve üreticisi, Priority 1/2, Clock Class, doğruluk, zaman kaynağı, Sync ve Announce hızı, tek/iki adımlı çalışma ve istemci sayısı.

**Tablodaki sütunlar:**

| Sütun | Anlamı |
|---|---|
| Rol | Master (Announce gönderen), İstemci (Delay_Req / Pdelay gönderen), Bu PC (master modu) |
| Alan | PTPv2 domain numarası ya da PTPv1 alt alanı (ör. `_DFLT`) |
| Clock ID / Üretici | Saatin kimliği; MAC'ten üretilmişse üretici adı gösterilir |
| P1/P2, Class, Doğruluk | Announce mesajındaki grandmaster bilgileri |
| Sync/s, Ann./s | Saniyedeki mesaj sayısı (istemcilerde Delay_Req hızı) |
| Yakl. fark | PTP saati ile bu bilgisayarın saati arasındaki yaklaşık fark. `1970`: grandmaster gerçek saate ayarlı değil |
| Jitter | Sync mesajlarının varış aralığındaki sapma |

- **Yeşil satır:** domain'in en iyi master'ı.
- **Kırmızı satır:** çakışan ya da susmuş master.
- **Excel'e aktar** tabloyu renkli bir `.xlsx` dosyasına kaydeder; **Listeyi temizle** sayaçları sıfırlar.

Olası profil, domain ve mesaj aralıklarından tahmin edilir: domain 127 + Announce 4/s → SMPTE ST 2059-2; domain 0 + Sync 8/s → AES67 / Dante PTPv2; PTPv1 → Dante varsayılanı.

## Uyarılar {#uyarilar}

- **Birden fazla grandmaster:** Aynı domain'de farklı grandmaster'lar duyuru yapıyor. Normalde kaybeden pasife geçer; geçmiyorsa domain/profil ayarı yanlıştır.
- **Master'dan duyuru gelmiyor:** Son 3 Announce aralığında mesaj gelmedi (kablo, switch, IGMP veya GM arızası).
- **Clock class:** 248 serbest çalışma (referans yok), 7/14 holdover, 52/58/187/193 referans kaybı.
- **Sync seyrek:** Gelen Sync hızı beklenenin yarısından az; paket kaybı veya IGMP sorunu olabilir.
- **PTP zamanı 1970:** Grandmaster gerçek saate bağlı değil. Senkron için sorun değildir, zaman damgaları için GM'i GPS/NTP'ye bağlayın.
- **Birden fazla domain / PTPv1 + PTPv2:** Bilgi amaçlıdır; Dante'de AES67 modu açıksa ikisi birlikte görülür.

## Master (simülatör) modu {#master}

Sahada henüz grandmaster yokken bilgisayarı geçici bir PTPv2 grandmaster yapar: Announce, Sync ve Follow_Up gönderir, Delay_Req'lere Delay_Resp ile cevap verir.

1. Önce dinlemeyi başlatın.
2. Profil (AES67, ST 2059-2, IEEE 1588 varsayılan), domain, Priority 1/2 ve class seçin.
3. **Master'ı başlat**'a basın ve uyarıyı onaylayın.

- Varsayılan **P1 250 / class 248**: ağda gerçek bir grandmaster varsa o kazanır.
- Ağda daha iyi bir master görülürse program kendiliğinden **pasife geçer** ve yayını durdurur (BMCA).
- Dinleme durunca ya da program kapanınca yayın durur.

> **Sadece test ve lab için.** Yazılım zaman damgası yüzünden saat yüzlerce mikrosaniye oynayabilir. Canlı yayın ağında kullanmayın. Dante cihazları varsayılan olarak PTPv1 kullanır; bu modu ancak AES67 modu açıksa takip ederler.


## Güncelleme {#guncelleme}

Program açılışta internetten yeni sürüm olup olmadığına bir kez bakar. İnternet yoksa hiçbir şey göstermez.

- Yeni sürüm varsa başlıkta "by Kamil Özgen · Technoscope" yazısının yerinde sarı bir bağlantı çıkar: **Yeni sürüm vX.Y hazır · Güncelle**.
- Bağlantıya basınca program onay ister. **Evet** derseniz yeni sürümü indirir, aynı klasöre koyar, yeni sürümü açar ve eski exe'yi siler.
- Program kendiliğinden hiçbir şey kurmaz. Siz basmadıkça bir şey değişmez.
- Dinleme ya da Master modu açıksa önce durdurun.
- Ayarlarınız korunur.
- Program yazılamayan bir klasördeyse sürüm sayfası tarayıcıda açılır; yeni zip'i oradan indirin.
- Masaüstü kısayolu eski exe'yi gösteriyorsa yeni exe için kısayolu yeniden oluşturun (dosya adında sürüm numarası var).
## Sorunlar {#sorunlar}

- **Hiç mesaj gelmiyor:** Doğru kart mı seçili? Switch'te IGMP snooping varsa bir querier açık mı? PTP başka bir VLAN'da mı? Güvenlik duvarı kuralı eklendi mi (program yönetici olarak açılmalı)?
- **Port meşgul:** Dante Controller / DVS açıksa kutucuğu işaretleyin. Program portu tutan uygulamanın adını günlüğe yazar.
- **Sadece istemciler görünüyor:** Master başka bir VLAN'da ya da switch Announce/Sync mesajlarını bu porta iletmiyor olabilir.
- **Yakl. fark büyük:** Bu bilgisayarın saati yanlış olabilir; PTP grandmaster'ın değil. Karşılaştırma amaçlıdır.
- Soru ve öneriler için programdaki **İletişim** bağlantısını kullanın.
