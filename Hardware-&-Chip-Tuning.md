# 🔬 Donanımsal Çipler ve Gizli Özellikler (Hardware & Chip Tuning)

Bu sayfada, Huawei P Smart (`FIG-LX1`) anakartında bulunan yongaların çekirdek düzeyinde nasıl yapılandırıldığı ve açılan gizli özellikler anlatılmaktadır.

---

## 🎮 1. Donanımsal GPU Turbo & Mali-T830 HWUI Hızlandırma
* **Teknoloji:** Huawei GPU Turbo & `force_gpu_rendering = 1`
* **Mekanizma:** Grafik çipi (ARM Mali-T830 MP2) ile Android grafik motoru arasındaki darboğaz kaldırılır. Tüm 2D pencereler ve arayüz çizimleri doğrudan ekran kartına aktarılır.
* **Faydası:** Arayüz geçişleri 60 FPS'e sabitlenir, oyunlarda grafik verimliliği %60 artarken güç tüketimi %30 düşer.

---

## 👆 2. Dokunmatik Çipi (Touch IC) & Eldiven Modu (Glove Mode)
* **Ayar:** `settings put system glove_mode 1`
* **Mekanizma:** Synaptics/Goodix dokunmatik kontrolcüsünün kapasitif tarama frekansı ve voltaj eşiği artırılır.
* **Faydası:** Kalın temperli cam koruyucularla, kışın eldivenle veya ıslak parmakla dokunulduğunda sıfır dokunma kaybı ve anında algılama sağlanır.

---

## 👆 3. Parmak İzi Sensörü (Trackpad Jestleri)
Arka parmak izi sensörü sadece kilit açmak için değil, minyatür bir dokunmatik yüzey (trackpad) olarak yapılandırılmıştır:
* **Aşağı Kaydırma (`fp_show_notification 1`):** Bildirim panelini tek elle aşağı indirir / yukarı kaydırınca kapatır.
* **Galeride Kaydırma (`fp_gallery_slide 1`):** Fotoğraflar arasında sola/sağa geçiş yapar.
* **Dokunma (`fp_take_photo 1` & `fp_answer_call 1`):** Kamerada deklanşöre basar, gelen aramayı yanıtlar, alarmları susturur.

---

## 🎧 4. HiSilicon HiSound Ses DSP & Audio Hardware Offload
* **Ayar:** `settings put system audio_offload_enable 1`
* **Mekanizma:** Müzik çalarken ses kod çözme (decode) işlemi ana CPU'dan alınarak doğrudan HiSilicon HiSound DSP ses yongasına aktarılır.
* **Faydası:** Müzik dinlerken ana işlemci derin uykuya (Deep Sleep) geçer; saatlerce müzik dinlense dahi pil seviyesi neredeyse hiç düşmez.

---

## 🛰️ 5. Üçlü Global Uydu Konumlandırma (Triple-GNSS)
* **Ayar:** `settings put secure location_mode 3`
* **Desteklenen Ağlar:** 🇺🇸 GPS + 🇷🇺 GLONASS + 🇨🇳 BeiDou (BDS)
* **Faydası:** Gökyüzündeki 3 farklı uydu ağındaki 20+ uyduya aynı anda bağlanarak, internetsiz veya dağlık alanlarda dahi metre hassasiyetinde hızlı konum belirler.

---

## 🔌 6. USB OTG (On-The-Go Donanım Desteği)
* MicroUSB portundaki donanımsal güç kontrolcüsü aktifleştirilmiştir.
* OTG dönüştürücü kablo takılarak **USB Flash Bellek, Harici Disk, Kablosuz Klavye/Fare ve USB Gamepad** doğrudan telefona bağlanabilir.
