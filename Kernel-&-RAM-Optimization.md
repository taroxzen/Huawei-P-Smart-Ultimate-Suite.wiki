# ⚡ Çekirdek (Kernel) ve RAM Optimizasyonu

Bu sayfada, Kirin 659 işlemcisinin ve 3 GB LPDDR3 belleğin en yüksek hız ve verimlilikte çalışmasını sağlayan çekirdek optimizasyonları açıklanmaktadır.

---

## 🚀 1. Ahead-of-Time (AOT Speed) Makine Kodu Derlemesi

### Standart Android (JIT - Just-in-Time) Nasıl Çalışır?
Normalde Android, uygulamaları çalıştırırken Java Bytecode'u anlık olarak makine koduna yorumlar. Bu durum işlemciye sürekli ek yük bindirir, gecikmelere ve pil kaybına yol açar.

### AOT Speed Derlemesi Ne Yapar?
`cmd package compile -m speed -f <package>` komutu ile tüm uygulamaların kodları doğrudan Kirin 659 Cortex-A53 çekirdeklerinin doğrudan anlayacağı **saf ELF ARM64 makine ikili dosyalarına (`.odex` / `.art`)** derlenir.
* **Kazanım:** Uygulama açılış süreleri %40-60 kısalır; dokunma tepkileri anında gerçekleşir.

---

## 🧠 2. RAM ve Arka Plan Görev Yöneticisi İyileştirmesi

### Huawei PowerGenie Kapatılması
Huawei'nin fabrika yazılımında bulunan `PowerGenie` arka plan katili, kullanıcı uygulamalar arasında geçiş yaparken arka plandaki uygulamaları zorla kapatır.
* `pm disable-user --user 0 com.huawei.powergenie` yapılarak bu agresif kısıtlama kaldırıldı.

### Çoklu Görev (Multitasking) Genişletmesi
* `settings put global app_standby_enabled 0` -> Android'in arka plandaki uygulamaları uykuya alma mekanizması kapatıldı.
* `settings put global max_cached_processes 36` -> RAM'de hazır bekletilen süreç limiti artırıldı.
* **Sonuç:** Uygulamalar arası geçişte sayfalar yeniden yüklenmez, kaldığınız yerden anında devam eder.

---

## 💾 3. eMMC Flash Depolama NAND Hücre Bakımı (FSTRIM)
* Flash belleklerde silinen dosyalardan kalan kirli bloklar yazma hızlarını düşürür.
* `sm fstrim` komutu eMMC flash depolama çipine donanımsal trim sinyali göndererek kullanılmayan sektörleri temizler; disk I/O okuma ve yazma hızlarını ilk günkü seviyesine getirir.
