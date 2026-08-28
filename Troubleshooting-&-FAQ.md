# 🛠️ Sorun Giderme ve SSS (Troubleshooting & FAQ)

Bu sayfada, kurulum sırasında veya sonrasında karşılaşılabilecek durumlar ve çözümleri yer almaktadır.

---

## ❓ 1. "No device attached" veya "Cihaz Bulunamadı" Hatası

### Çözüm:
1. Telefonun ekran kilidini açın.
2. **Ayarlar > Sistem > Geliştirici Seçenekleri > USB Hata Ayıklama**'nın açık olduğundan emin olun.
3. Kabloyu çıkarıp tekrar takın; telefon ekranında *"Bu bilgisayara her zaman izin ver"* uyarısı çıktığında **Tamam**'a basın.
4. USB bağlantı modunu bildirim panelinden **Dosya Aktarımı (MTP)** olarak seçin.

---

## ❓ 2. Telefonu Yeniden Başlattığımda Ayarlarım Silinir mi?

**HAYIR.** Yaptığımız tüm işlemler Android'in kalıcı SQLite ve XML sistem veritabanlarına (`settings_global.xml`, `package-restrictions.xml`, `runtime-permissions.xml`) yazılmıştır. Telefon 100 kez yeniden başlasa bile tüm ayarlar, dondurulan uygulamalar ve izinler korunur.

---

## ❓ 3. Bankacılık Uygulamaları Çalışır mı?

**EVET.** Bu paket telefona Root atmadığı ve Bootloader kilidini modifiye etmediği için **Google Play Protect, SafetyNet ve bankacılık güvenlik kontrolleri %100 geçer**. Tüm bankacılık ve kamu uygulamaları sorunsuz çalışır.

---

## ❓ 4. Fabrika Ayarlarına Geri Dönebilir miyim?

**EVET.** Dilediğiniz an klasördeki **`RESTORE_ORIGINAL.bat`** dosyasına çift tıklayarak dondurulan tüm Huawei uygulamalarını geri açabilir ve ayarları orijinal haline döndürebilirsiniz.
