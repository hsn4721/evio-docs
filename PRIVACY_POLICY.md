# Gizlilik Politikası — Evio

**Son güncelleme:** 22 Mayıs 2026
**Geçerli sürüm:** 1.0

## 1. Veri Sorumlusu

Evio uygulaması, **Hasan Düz** ("Geliştirici", "biz") tarafından geliştirilmiş ve sunulmaktadır.

- E-posta: hsnduz@hotmail.com
- Uygulama adı: Evio — Ev Bütçesi & Aile Yönetimi

## 2. Toplanan Veriler

Evio aşağıdaki kişisel verileri işler:

### 2.1 Hesap Bilgileri
- **E-posta adresi** (üye olurken)
- **Ad / görünen isim** (üye olurken)
- **Profil fotoğrafı** (opsiyonel, Google ile giriş yapanlar için)
- **Şifre** (Firebase Authentication tarafından şifrelenmiş şekilde saklanır)

### 2.2 Uygulama İçi Veriler
- **Ev (household) adı ve davet kodu**
- **Aile rolü** (Anne / Baba / Oğul / Kız / Eş / Diğer)
- **Market listeleri** (ürün adı, miktar, fiyat, kategori)
- **Faturalar** (ad, kategori, tutar, vade tarihi, yinelenme bilgisi)
- **Harcamalar** (kategori, tutar, tarih, not)
- **Bütçe limitleri** (kategori bazlı aylık limit)
- **Aylık gelir** (sadece ev sahibi görür, şifreli özel doc'ta)

### 2.3 Cihaz / Teknik Veriler
- **FCM Token** (push bildirim için)
- **Cihaz dili / saat dilimi**
- **Uygulama sürümü**
- **Crash raporları** (Firebase Crashlytics — opsiyonel)

### 2.4 Toplamadığımız Veriler
- ❌ Konum bilgisi
- ❌ Kişiler / Rehber
- ❌ Reklam ID
- ❌ Çevrimiçi davranış / analitik dışı izleme
- ❌ Ödeme bilgileri (üyelik IAP üzerinden — Apple/Google saklar, biz görmeyiz)

## 3. Veriler Nasıl Kullanılır

Topladığımız verileri **yalnızca** şu amaçlarla işleriz:

1. **Hesap doğrulama** ve oturum yönetimi
2. **Aile/ev paylaşımı** — davet kodu ile bağlanan aile üyeleri arasında veri senkronizasyonu
3. **Bildirimler** — fatura vadesi, market listesi paylaşımı, bütçe uyarısı
4. **Hizmet geliştirme** — crash raporu ile hata düzeltme
5. **Yasal yükümlülükler** — KVKK, vergi mevzuatı, mahkeme talepleri

## 4. Veriler Nerede Saklanır

- **Google Firebase** (Avrupa — europe-west1 / eur3 bölgesi)
  - Authentication, Firestore, Cloud Functions, Storage
- **Cihazınızda** (yerel bildirimler için bazı veriler önbelleğe alınır)

Veriler **AB Veri Koruma Standartlarına (GDPR)** ve **6698 sayılı KVKK**'ya uygun olarak korunur.

## 5. Veriler Kiminle Paylaşılır

- **Davet kodu ile eklediğiniz aile üyeleri** — Sadece kendi evinizin verilerini görürler.
- **Google Firebase** — Veri saklayan altyapı sağlayıcımız (alt-işleyici).
- **Apple / Google Play (IAP)** — Üyelik satın aldıysanız ödeme bilgisi.
- **Hiç kimse başkası** ile veriniz paylaşılmaz, satılmaz, kiralanmaz.

## 6. Gelir Bilgisi Gizliliği

- Ev sahibi tarafından girilen **aylık gelir tutarı**, Firestore'da özel bir alt-koleksiyonda saklanır.
- Firebase güvenlik kuralları ile **sadece ev sahibinin** okuma izni vardır.
- Aile üyeleri ham geliri **göremez** — sadece bütçe doluluk oranını görürler.

## 7. Kullanıcı Hakları (KVKK & GDPR)

Kişisel verileriniz üzerinde aşağıdaki haklara sahipsiniz:

- ✅ **Erişim**: Hangi verilerin işlendiğini öğrenme
- ✅ **Düzeltme**: Hatalı verilerin güncellenmesini talep etme
- ✅ **Silme**: Hesabınızın ve tüm verilerinizin silinmesini talep etme
- ✅ **Taşınabilirlik**: Verilerinizi yapılandırılmış bir formatta alma
- ✅ **İtiraz**: Veri işleme faaliyetlerine itiraz etme
- ✅ **Çekilme**: Onayınızı geri alma

Bu hakları kullanmak için: **hsnduz@hotmail.com** adresine e-posta gönderin. **30 gün** içinde cevap verilir.

## 8. Veri Silme

- **Uygulama içinden silme:** Profil → Ayarlar → "Hesabı Sil" (yakında eklenecek)
- **E-posta ile talep:** hsnduz@hotmail.com — adresi belirtin, **30 gün içinde** tüm verileriniz Firestore'dan silinir.

## 9. Çocukların Gizliliği

Evio **13 yaş altı çocuklara yönelik değildir**. 13 yaş altı kullanıcılardan bilerek veri toplamayız. Eğer böyle bir veri tespit edersek derhal silinir.

## 10. Çerezler ve İzleme

Uygulamada çerez yoktur. Üçüncü-parti reklam SDK'sı kullanılmamaktadır.

## 11. Politika Değişiklikleri

Bu politika güncellenebilir. Önemli değişiklikler **uygulama içi bildirim** ile duyurulur. Güncel sürüm her zaman bu sayfada bulunur.

## 12. İletişim

**Sorularınız, talepleriniz, şikayetleriniz için:**

- 📧 E-posta: **hsnduz@hotmail.com**
- 📱 Uygulama: Profil → "Geri Bildirim"

---

**Kişisel Verileri Koruma Kurumu (KVKK)** şikayet hakkı: [kvkk.gov.tr](https://www.kvkk.gov.tr)
