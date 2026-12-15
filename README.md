# CyberFi AgentDesk

Windows, Mac veya Android cihazınız için önizleme sürümünü indirin. Uygulamayı kullanmak için CyberFi hesabınızla giriş yapın.

| Platform | İndir | Kurulum |
| --- | --- | --- |
| Windows 64 bit | [0.15.11 · EXE](https://github.com/CyberfiTechh/CyberFi-AgentDesk-Downloads/releases/download/preview-0.15.11/CyberFi-AgentDesk-0.15.11-Windows-x64.exe) | Kurucu imzasızdır. Windows yayıncı uyarısı gösterebilir. |
| Mac · Apple Silicon (M serisi) | [0.15.11 · DMG](https://github.com/CyberfiTechh/CyberFi-AgentDesk-Downloads/releases/download/preview-0.15.11/CyberFi-AgentDesk-0.15.11-macOS-arm64.dmg) | Disk kalıbını açıp uygulamayı Uygulamalar klasörüne sürükleyin. |
| Android · ARM64 | [AgentDesk Lab 2.5.3 · APK](https://github.com/CyberfiTechh/CyberFi-AgentDesk-Downloads/releases/download/preview-0.15.11/CyberFi-AgentDesk-Lab-2.5.3-Android-arm64.apk) | Önizleme APK’sı önceki Lab sürümüyle aynı Android Debug sertifikasını kullanır. |

**Mac kullanıcıları için** Apple Silicon paketi Developer ID ile imzalandı ve Apple noter onayı doğrulandı.

## Bu önizlemede neler değişti?

Windows ve Mac’te proje hafızası eşitlenirken proje kimliği ve kayıt özeti birlikte denetlenir. Android Lab’de dosya aktarımı veri geldikçe devam eder. Güncellemeleri Ayarlar → Lab güncellemeleri bölümünden kontrol edebilirsiniz.

## GitHub bağlantı ayarları

**Ayarlar → Genel → GitHub CLI** bölümünde bu bilgisayardaki ve CyberFi Agent Server’daki GitHub hesaplarını ayrı ayrı kontrol edebilirsiniz. Sunucu bağlantısı yoksa bilgisayarınızdaki hesap sunucunun yerine kullanılmaz.

1. CyberFi hesabınızla oturum açın ve sunucunun bağlanmasını bekleyin.
2. Sunucu hesabı bağlı değilse **Sunucuda GitHub’a giriş yap** seçeneğine tıklayın. Terminalde GitHub.com, HTTPS ve tarayıcıyla giriş seçeneklerini seçin.
3. Bu cihazda [GitHub cihaz girişini](https://github.com/login/device) açın. Yalnız kendi başlattığınız oturumun kodunu girin ve izinleri kontrol edin. Kodunuzu kimseyle paylaşmayın.
4. Hesapları yenileyin ve kullanıcı adınızı doğrulayın. Yeni proje oluştururken depo sahibini, adını ve gizlilik seçeneğini kontrol edin. Depo oluşturmayı onayladığınızda proje dosyaları GitHub’a gönderilir.

Android Lab 2.5.3 ile sohbet içindeki MP4 çıktılarını açabilirsiniz. Video en fazla 512 MB olabilir. Oynatma geçici indirme tamamlandığında başlar.

## Yeni klasör ve proje doğrulama

Windows ve Mac’te CyberFi Agent Server’ı seçin. **Yeni klasör** ile klasörü oluşturun, ardından **Bu klasörü kullan** ile proje hazırlığına geçin. Klasör doğrulama ve Git hazırlığı için sunucu bağlantısı düzeltildi.

Yerel sohbetler bilgisayarda kalır. Eski bulut hizmetinin ücretsiz saat ve sohbet taşıma önerisi kaldırıldı. Sunucuda çalışmak için CyberFi Agent Server üzerinde proje açın.

## Kitap tasarımı

Masaüstü paketi kitap tasarımı becerisini ve çizim kütüphanesini içerir. Android üzerinden bu araçları kullanmak için bilgisayarınıza veya CyberFi Agent Server’a bağlanın.

## Ajanlar ve MCP araçları

Windows ve Mac paketleri 307 beceri ve 42 alt ajan rolü içerir. Ajanlar görev kapsamına ve kullanıcı izinlerine uygun araçları değerlendirir. Android uygulaması aynı araçlara eşleştirilmiş bilgisayar veya CyberFi Agent Server üzerinden erişir.

| Araç | Kullanım |
| --- | --- |
| Matematik | Codex ve Claude Code ile işlem ve sonuç doğrulama |
| Eğitim | 2026–2027 için 5–8. sınıf matematik konularının kısmi dizini ve kaynak PDF bağlantıları |
| Proje haritası | Proje kökünde `graphify-out/graph.json` varsa salt okunur ilişki sorguları |
| Hukuk Arşivi | Aktif CyberFi oturumuyla çevrimiçi karar araması. Sorgu CyberFi hizmetine iletilir. Kişisel veya gizli bilgiler girmeyin. |

Matematik, eğitim ve proje haritası araçları oturumu çalıştıran bilgisayarda veya CyberFi Agent Server’da çalışır. Mevcut özel matematik ve Graphify bağlantıları önceliklidir.

## Proje hafızası

Masaüstü 0.15.11 sürümünde yerel projenin ayarlarından **Genel → Hafıza eşitleme** bölümüne gidin. Doğru sunucu projesini seçip **Eşleştir ve eşitle** düğmesine basın. Açık uygulama bağlantı varken kayıtlı proje notlarını yaklaşık 30 saniyede bir eşitler. Sonraki silmeler de aktarılır. İki kopya farklı düzenlendiyse ikisi de korunur. Eşleştirmeyi kaldırmak notları silmez.

## Dosya doğrulama

[0.15.11 önizlemesinin SHA-256 değerlerini kontrol edin](https://github.com/CyberfiTechh/CyberFi-AgentDesk-Downloads/releases/download/preview-0.15.11/SHA256SUMS.txt). GitHub’ın otomatik oluşturduğu “Source code” arşivleri yalnızca bu indirme sayfasının dosyalarını içerir.



