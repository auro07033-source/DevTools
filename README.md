# Activity Tracker Pro

Android uygulama kullanım geçmişini cihazda tutan Kotlin projesi. Teknolojiler: Jetpack Compose, Material 3, MVVM, Room, Coroutines ve Hilt.

## Özellikler
- Kullanıcının açıkça başlattığı/durdurduğu foreground service
- UsageStatsManager üzerinden uygulama ön plana geçiş olayları
- Room yerel veritabanı
- Activity adı (Android'in sağladığı durumlarda), paket adı, uygulama adı ve zaman
- Arama, tümü/bugün/son 7 gün filtreleri
- En çok kayıt üreten ilk 3 uygulama
- Kayıtları silme ve sistem açık/koyu tema desteği
- GitHub Actions APK artifact'i ve her başarılı push'ta GitHub Release

## Android kısıtlamaları ve izinler
- İlk kullanımda "İzin ver" seçeneğiyle Android Kullanım erişimi ayarını açın ve Activity Tracker Pro'ya izin verin.
- Android 10+ `ACTIVITY_RESUMED` olayını sağlar. Bazı cihazlarda `className` boş olabilir; bu durumda "Activity adı sunulmadı" yazılır. Android her üreticide tam Activity geçmişi garantilemez.
- İzleme, kullanıcı tarafından ekrandaki Başlat düğmesiyle başlatılan kalıcı bildirimli foreground service ile yapılır. Durdur düğmesi servisi kapatır.
- Android 13+ bildirim izni istenir. Android 14+ özel kullanım foreground service türü ve izni manifestte tanımlıdır.
- `QUERY_ALL_PACKAGES` paket adlarından uygulama etiketini çözmek için kullanılır. Google Play'de bu izin kısıtlıdır; mağaza yayını öncesi Play politika uygunluğu değerlendirilmelidir.
- Android üreticilerinin pil/arka plan kısıtlamaları servis devamlılığını etkileyebilir.

## GitHub ile APK oluşturma
1. ZIP'i açın; `settings.gradle.kts`, `build.gradle.kts`, `app/` ve `.github/` klasörleri doğrudan depo kökünde olmalı. ZIP dosyasını tek başına depoya koymak yeterli değildir.
2. Bu dosyaları GitHub deposunun `main` veya `master` dalına yükleyip push edin.
3. GitHub > Actions > Android APK Build çalışmasını kontrol edin.
4. Başarılı işlemde Actions artifact bölümünden `Activity-Tracker-Pro-APK` dosyasını indirin. Aynı push için GitHub Releases bölümünde de sürüm kaydı oluşur.
5. İsteğe bağlı sürüm etiketi: `git tag v1.0.1 && git push origin v1.0.1`

## Yerel derleme
Android Studio ile projeyi açıp Gradle Sync yaptıktan sonra `:app:assembleDebug` görevini çalıştırın. APK:
`app/build/outputs/apk/debug/app-debug.apk`

## Gizlilik
Uygulama internet izni istemez ve ağ üzerinden veri gönderme kodu içermez. Geçmiş kayıtları Room veritabanında cihazda saklanır. Uygulama kaldırıldığında Android uygulamaya ait yerel verileri siler.
