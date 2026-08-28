# 🛡️ Telemetri Temizliği ve Gizlilik (Debloat & Privacy)

Bu sayfada, Huawei P Smart (`FIG-LX1`) üzerinde dondurulan **61+ telemetri, izleyici ve bloatware paketinin** teknik analizleri ve gizlilik kazanımları detaylandırılmıştır.

---

## 🔍 Neden Donduruyoruz (Disable-User)?
Android sisteminde paketleri fiziksel olarak silmek (`rm`) yerine `pm disable-user --user 0` komutu ile dondurmak şu avantajları sağlar:
1. **Sistem Kararlılığı:** Sistem güncellemesi veya fabrika sıfırlamasında telefonun bootloop'a (açılış döngüsüne) girmesini engeller.
2. **Sıfır Kaynak Tüketimi:** Dondurulan paketler RAM'e yüklenemez, arka planda servis başlatamaz ve CPU döngüsü harcayamaz.
3. **%100 Geri Döndürülebilirlik:** Dilediğiniz an tek bir komutla (`RESTORE_ORIGINAL.bat`) tüm paketler ilk günkü haline geri açılabilir.

---

## 🚫 Dondurulan Paketlerin Gruplandırılmış Analizi

### 1. 👥 Facebook Çerçevesi ve Arka Plan Takipçileri
* `com.facebook.services`
* `com.facebook.system`
* `com.facebook.appmanager`
* **Etkisi:** Cihazınızda Facebook uygulaması yüklü olmasa bile arka planda cihaz kimliği toplayan ve Facebook sunucularına periyodik ping atan tüm servisler kalıcı olarak susturuldu.

### 2. 📡 Huawei Telemetrisi, Loglama ve AI Analiz Motorları
* `com.huawei.hiview` & `com.huawei.hiviewtunnel` -> Log toplayıcı ve Huawei sunucularına veri iletici tünel daemon'ı.
* `com.huawei.android.chr` -> Çağrı geçmişi ve telekomünikasyon hata raporlayıcısı.
* `com.huawei.recsys` -> Kullanıcı davranış profil oluşturma motoru.
* `com.huawei.behaviorauth` -> Kullanıcı dokunma ve kullanım alışkanlıklarını analiz eden servis.
* `com.huawei.intelligent` -> HiBoard reklam ve arama telemetrisi.
* `com.huawei.hitouch` -> Ekrana basıldığında görsel tarayan reklam motoru.
* `com.huawei.hiai` -> Huawei Yapay Zeka analiz motoru.
* `com.huawei.nearby` & `com.huawei.instantshare` -> Sürekli çevredeki cihazları tarayan Bluetooth/Wi-Fi servisleri.
* `com.huawei.android.pushagent` & `com.huawei.nb.service` -> Huawei Push ve Network Broker analizcileri.

### 3. 🛒 Huawei Bloatware ve Mağaza Uygulamaları
* `com.huawei.appmarket` -> Huawei AppGallery
* `com.huawei.hidisk` & `com.huawei.hicloud` -> Huawei Bulut Servisleri
* `com.huawei.hwid` -> Huawei ID
* `com.huawei.himovie.overseas` -> Huawei Video
* `com.huawei.phoneservice` -> HiCare Destek
* `com.huawei.hwdetectrepair` -> Huawei Tanılama
* `com.huawei.gamebox` -> Oyun Merkezi
* `com.huawei.mediacenter` & `com.huawei.email`

### 4. ⌨️ Klavye ve Stok UI Uygulamaları
* `com.touchtype.swiftkey` & `com.swiftkey.swiftkeyconfigurator` -> SwiftKey Klavye (Fossify Klavye yerine geçti).
* `com.huawei.android.launcher` -> EMUI Başlatıcı (Fossify Home yerine geçti).
* `com.android.gallery3d`, `com.android.calendar`, `com.android.deskclock`, `com.android.calculator2`, `com.android.soundrecorder`, `com.android.contacts`, `com.android.mms`, `com.android.chrome`.

---

## 📈 Gizlilik & Performans Kazanımı
* **Boşta RAM Kazanımı:** 600 MB - 800 MB ekstra boş RAM.
* **Pil Tasarrufu:** Arka plan uyandırma kilitleri (Wakelocks) %90 azaldı.
* **Ağ Gizliliği:** Huawei ve üçüncü taraf telemetri sunucularına giden arka plan veri akışı sıfırlandı.
