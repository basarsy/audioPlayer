# Java Audio Player

Bu proje, Java'nın `javax.sound.sampled` kütüphanesini kullanarak `.wav` formatındaki ses dosyalarını kontrol etmenizi sağlayan basit bir konsol uygulamasıdır.

## 🚀 Özellikler

Uygulama çalıştırıldığında aşağıdaki komutlar kullanılabilir:
* **P (Play):** Sesi oynatır.
* **S (Stop):** Sesi duraklatır.
* **R (Reset):** Ses pozisyonunu başa sarar.
* **Q (Quit):** Kaynağı serbest bırakır ve uygulamadan çıkar.

## 🛠️ Kurulum ve Gereksinimler

1.  **Java JDK:** Bilgisayarınızda Java JDK yüklü olmalıdır.
2.  **Dosya Yapısı:** Ses dosyanızın `src/` yolunda bulunduğundan emin olun.
3.  **Çalıştırma:**
    * `Main.java` dosyasını derleyin: `javac Main.java`
    * Uygulamayı başlatın: `java Main`

## ⚠️ Hata Yönetimi

Kod içerisinde aşağıdaki durumlar için hata yakalama mekanizmaları mevcuttur:
* Dosyanın belirtilen yolda bulunamaması (`FileNotFoundException`).
* Desteklenmeyen ses formatları (`UnsupportedAudioFileException`).
* Ses hattının meşgul veya ulaşılamaz olması (`LineUnavailableException`).
* Genel giriş/çıkış hataları (`IOException`).

---