# ⚡ Kurulum ve Başlangıç Kılavuzu (Installation Guide)

Bu rehber, herhangi bir yeni Windows bilgisayarda **AI, Android Studio veya harici yazılım kurulumu gerekmeden** paketi nasıl 1-tıkla çalıştıracağınızı açıklar.

---

## 📋 Ön Gereksinimler

* **İşletim Sistemi:** Windows 10 veya Windows 11 (64-bit)
* **Telefon:** Huawei P Smart (`FIG-LX1`) - EMUI 9.1 / Android 9.0
* **Kablo:** Orijinal veya veri aktarımı destekleyen kaliteli MicroUSB kablosu

---

## 🛠️ Adım 1: Telefonda USB Hata Ayıklamayı Açın

1. Telefonunuzun **Ayarlar > Sistem > Telefon Hakkında** menüsüne gidin.
2. **"Derleme Numarası"** (Build Number) satırına **7 kez art arda dokunun**.
   * *(Ekranda "Artık bir geliştiricisiniz!" bildirimi çıkacaktır).*
3. Geri gelin ve **Ayarlar > Sistem > Geliştirici Seçenekleri** menüsüne girin.
4. **"USB Hata Ayıklama"** (USB Debugging) anahtarını açın.
5. Telefonu USB kablosuyla bilgisayara bağlayın.
6. Telefon ekranında beliren **"Bu bilgisayardan USB hata ayıklamaya her zaman izin verilsin mi?"** penceresinde **"Her zaman izin ver"** kutucuğunu işaretleyin ve **Tamam**'a dokunun.

---

## 🚀 Adım 2: Optimizasyon Paketini Çalıştırın

Proje klasörünü bilgisayarınıza indirdikten sonra iki çalıştırma seçeneğiniz vardır:

### Seçenek A: 1-Tıkla Tam Otomatik Kurulum (Önerilen)
* **`RUN_ALL_OPTIMIZATIONS.bat`** dosyasına çift tıklayın.
* Betik sırasıyla:
  1. Cihaz bağlantısını doğrular.
  2. 61+ Huawei/Facebook telemetrisini dondurur.
  3. 19 FOSS uygulamasını kurar ve tüm izinleri tanımlar.
  4. AOT saf makine kodu derlemesini başlatır.
  5. GPU Turbo, Eldiven modu ve Parmak İzi Jestlerini açar.
  6. Arayüz ve ses hızlandırmalarını uygular.
* İşlem 1-2 dakika içinde tamamen otomatik olarak biter! 🎉

### Seçenek B: Etkileşimli Menü ile Adım Adım Kurulum
* **`RUN_OPTIMIZER.bat`** dosyasına çift tıklayın.
* Açılan konsol menüsünden dilediğiniz modülü (1'den 7'ye kadar) bağımsız olarak çalıştırabilir veya `[A]` tuşlayarak hepsini birden kurabilirsiniz.

---

## 📊 Kurulum Sonrası Kontrol
Kurulum bittikten sonra telefonunuzda:
* **Fossify Başlatıcı (Home)** ana ekranınız olacaktır.
* **Fossify Klavye** varsayılan klavyeniz olacaktır.
* Durum çubuğunda canlı internet hız göstergesi belirecektir.
* Telefonunuzun arka parmak izi sensörünü aşağı kaydırarak bildirim panelini indirebilirsiniz.
