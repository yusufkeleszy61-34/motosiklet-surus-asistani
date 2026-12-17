# Motosiklet Sürüş Asistanı

Grup hâlinde sürüş yapan motosiklet sürücülerinin ekrana bakmadan ve elini gidondan çekmeden, kask içi Bluetooth interkom üzerinden temel güvenlik/mola uyarılarını (yakıt, tehlike, mola, konum) sesli olarak paylaşıp almasını hedefleyen **Android öncelikli** mobil uygulama projesi.

- **Hazırlayan:** Yusuf Keleş — Çanakkale Onsekiz Mart Üniversitesi, Alternatif Enerji Kaynakları Ön Lisans Programı
- **Proje Durumu:** Planlama ve erken prototip aşaması (`App.js` demo ekran taslağı hazır)
- **Geliştirme Yaklaşımı:** Tek geliştirici, bilgisayarsız, %100 bulut tabanlı (Casper Pad M10 tablet + akıllı telefon)

## Yazılım ve Bulut Mimarisi

| Katman | Araç / Teknoloji | Kullanım Amacı | MVP Maliyeti |
| :--- | :--- | :--- | :--- |
| Bulut Kod Editörü | GitHub Codespaces, Expo Snack | Bilgisayar olmadan tablet tarayıcısından kod yazma ve önizleme | 0 TL (ücretsiz kota) |
| AI Kod Asistanı | GitHub Copilot | Kod yazma ve hata ayıklama desteği | 0 TL (ücretsiz / öğrenci planı) |
| Mobil Çatı ve Derleme | React Native + Expo EAS Build | Bulutta Android `.apk` çıktısı üretip telefona kurma | 0 TL (EAS Free plan) |
| Sürüm Kontrolü | Git & GitHub | Kod yedekleme, sürüm takibi ve danışman paylaşımı | 0 TL |
| Backend ve Canlı Konum | Supabase (Alternatif: Firebase) | Kullanıcı girişi, grup odaları, anlık uyarı ve konum iletimi | 0 TL (Free plan) |
| Harita ve Rota | Mapbox (Alternatif: Google Maps) | Canlı grup konumu ve rota gösterimi | 0 TL (ücretsiz kota) |
| Sesli Okuma / Komut | `expo-speech` (TTS), `expo-speech-recognition` (STT) | Uyarıyı kaskta sesli okuma ve bas-konuş komutunu metne çevirme | 0 TL (yerleşik motor) |

### Teknik Notlar
- Standart **Expo Go**, ses tanıma ve Bluetooth HFP/SCO ses kanalı yönlendirmesi için yetersiz kaldığından **Expo Development Build (EAS Build)** kullanılacaktır.
- USB üzerinden bilgisayar destekli konsol takibi yapılmayacağı için uygulama içine **hata ve olay kayıt ekranı** eklenecektir.
- Yüksek lisans maliyeti ve pil tüketimi nedeniyle sürekli dinleme (*wake-word*) motorları MVP kapsamı dışında tutulmuştur.

## Güvenlik ve Gizlilik İlkeleri
- **Bas-Konuş Odağı:** Sürekli ortam dinlemesi yapılmaz; sesli komutlar yalnızca kask tuşu veya gidon butonuyla tetiklenir.
- **Veri Gizliliği:** Canlı konum ve uyarılar yalnızca aktif grup üyeleriyle paylaşılır; veritabanında ses kaydı tutulmaz.
- **Bağlantı Takibi:** Bluetooth veya internet kesildiğinde sürücüye sesli uyarı verilir.

## Tahmini Bütçe Özeti (Aralık 2026)

| Kalem | Önerilen Model / Seçenek | Tahmini Tutar |
| :--- | :--- | :--- |
| Geliştirme Bilgisayarı | Kullanılmayacak (Casper Pad M10 + Telefon, bulut) | 0 TL |
| Test İnterkomu (2'li Set) | Torima Ejeas V6pro+ Double | 5.143 TL |
| Gidon Telefon Tutucu | Anti-titreşim damperli model | 625 – 1.380 TL |
| Mağaza Yayın Hesabı | Google Play Console (25 USD, tek seferlik) | ~1.283 TL |

- **Tahmini Toplam MVP (Kask mevcutsa):** ~7.050 – 7.805 TL
- **Tahmini Toplam MVP (Kask yoksa, LS2 Rapid dahil 3.449 – 4.399 TL):** ~10.500 – 12.205 TL
- **Opsiyonel Kalemler:** Gidon Bluetooth medya butonu (~1.595 TL), Apple Developer Program (~5.079 TL/yıl)
- *Not: Kur yaklaşık 51,30 TL/USD üzerinden hesaplanmıştır. Yazılım belirli bir interkom markasına bağlı değildir; standart Bluetooth ses profiliyle çalışacak şekilde planlanmaktadır.*

## 6 Aylık Yol Haritası (Tek Geliştirici)

| Aşama | Süre | Hedeflenen Çıktılar |
| :--- | :--- | :--- |
| 1. Hazırlık ve Bulut Kurulumu | 1. Ay (1–4. Hafta) | Temel React Native/JS pratiği, GitHub Codespaces, Supabase ve EAS Build kurulumları |
| 2. Çekirdek Yazılım ve İlk APK | 2–3. Ay (5–12. Hafta) | Uygulama ekranları, bas-konuş TTS/STT, olay kayıt ekranı ve buluttan ilk `.apk` kurulumu |
| 3. Grup İletişimi ve Harita | 4. Ay (13–16. Hafta) | Supabase grup odası, anlık uyarı paylaşımı ve Mapbox canlı konum entegrasyonu |
| 4. İnterkom ve Saha Testi | 5. Ay (17–20. Hafta) | Bluetooth ses geçişleri, rüzgâr gürültüsü, pil ölçümü ve 2 telefonla sürüş testi |
| 5. Kapalı Test ve Yayın | 6. Ay (21–24. Hafta) | Google Play zorunlu 12 test kullanıcısıyla 14 günlük kapalı test ve üretim başvurusu |

## İlerleme Durumu
- [x] Problem tanımı, güvenlik ilkeleri ve bütçe analizi
- [x] Erken aşama arayüz akışı taslağı (`App.js`)
- [ ] Codespaces ve Expo EAS Build kurulumu
- [ ] İlk Development Build `.apk` ve masa başı TTS/STT testi
- [ ] Grup iletişimi, canlı konum ve saha testleri
-
