# Kahoot AI 3.0 — Offline

Soru ve şıkları metin olarak alır, telefondaki yerel modelle (MediaPipe LLM Inference) çözer.

## Doğrulama durumu
- Yapıldı: MainActivity.kt, Kotlin 2.0.21 ile Android API 23 sınıflarına ve MediaPipe için elle yazılmış taslak (stub) sınıflara karşı derlendi. Manifest aapt2 ile paketlendi.
- Yapılmadı: Gradle derlemesi (compileSdk 35 + gerçek MediaPipe kütüphanesi), APK üretimi, telefonda test.

## APK oluşturma (Android Studio)
1. Güncel Android Studio kur.
2. ZIP'i aç; File > Open ile `settings.gradle.kts` dosyasının bulunduğu klasörü seç.
3. Gradle senkronizasyonunu bekle (ilk seferde internet gerekir). Android SDK Platform 35 istenirse yükle.
4. Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK: 17 veya 21.
5. AGP yükseltme önerisi çıkarsa şimdilik uygulama.
6. Build > Build App Bundle(s) / APK(s) > Build APK(s) (bazı sürümlerde: Build > Generate App Bundles or APKs > Generate APKs).
7. APK: `app/build/outputs/apk/debug/app-debug.apk`

Terminalden: `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`)

## APK oluşturma (bilgisayarsız, GitHub Actions)
Proje dosyalarını (`.github` klasörü dahil, ZIP olarak değil) bir GitHub deposuna yükle. Actions sekmesinde "APK derle" işini aç; bittiğinde `app-debug` dosyasını indir.

## Model
1. https://huggingface.co/litert-community/Gemma3-1B-IT adresinde Gemma lisansını kabul et.
2. `gemma3-1b-it-int4.task` (yaklaşık 550 MB) dosyasını indir.
3. Uygulamada "Model seç (.task)" ile seç. Kopyalama için telefonda ek 550 MB boş alan gerekir.

`.litertlm` ve "web" adlı model dosyalarını seçme. En az 4 GB RAM'li, ARM64 gerçek telefon kullan; emülatör önerilmez.

## Telefonda test
Modeli yükle, uçak modunu aç, uygulamayı kapatıp yeniden aç, bir soru çözdür.

## Sınırlar
- Ekran yakalama, OCR, kayan pencere ve otomatik tıklama yoktur.
- 1B boyutundaki model, özellikle Türkçe sorularda sık yanlış cevap verebilir.
- Google, MediaPipe LLM Inference'ı bakım moduna aldı ve yerine LiteRT-LM öneriyor. Bu proje MediaPipe kullanmaya devam ediyor.
