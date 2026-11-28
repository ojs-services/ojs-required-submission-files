# OJS 3.3 için Zorunlu Gönderi Dosyaları

[Open Journal Systems (OJS)](https://pkp.sfu.ca/software/ojs/) için makale gönderisi sırasında zorunlu dosya yüklemelerini zorlayan genel eklenti.

**[English](README.md)**

## Bu Eklenti Neden Gerekli?

OJS, yazarların dosya yükleme adımını (Adım 2) tamamen atlamasına veya beklenen belgelerin yalnızca bir kısmını yüklemesine izin verir. Bu durum, editörlerin daha sonra takip etmesi gereken eksik gönderilere yol açar ve hakem sürecini yavaşlatır.

**Zorunlu Gönderi Dosyaları** eklentisi, editörlerin hangi makale bileşen türlerinin (örneğin Makale Metni, Üst Yazı, Telif Devir Formu) gönderim öncesi yüklenmesi gerektiğini belirlemesine olanak tanır. Yazarlar, hangi dosyaların gerektiğini ve hangilerinin yüklendiğini gösteren net bir panel görür.

## Özellikler

- **Dergi bazında yapılandırma** — Editörler, eklenti ayarları üzerinden mevcut makale bileşenlerinden zorunlu dosya türlerini seçer.
- **Özel yükleme paneli** — Adım 2'de standart OJS dosya listesinin üzerinde, tür bazında yükleme alanları içeren bir zorunlu dosyalar bölümü görüntülenir.
- **Anlık durum rozetleri** — Her zorunlu dosya türü için "Yüklendi" veya "Yüklenmedi" durumu açıkça gösterilir.
- **Otomatik yükleme** — Dosyalar seçilir seçilmez yükleme başlar, standart OJS davranışıyla uyumludur.
- **Kalıcı hata banneri** — Zorunlu dosyalar eksik olduğunda, hangi dosya türlerinin gerektiğini listeleyen kapanmayan bir hata banneri gösterilir.
- **Bilgi banneri** — Tüm zorunlu dosya türlerini listeleyen, tamamlandığında yeşile dönen bir bilgi banneri sürekli görünür.
- **Çift yönlü senkronizasyon** — Zorunlu panel üzerinden yüklenen dosyalar alttaki standart OJS listesinde de görüntülenir ve tam tersi. Silme işlemleri de senkronize kalır.
- **Doğrulama atlama koruması** — Eklenti, zorunlu dosyalar eksik olduğunda gönderi ilerlemesini sıfırlar; yazarların sayfa yenileme veya doğrudan URL erişimi ile doğrulamayı atlamasını önler.
- **İngilizce dil yedeği** — Arayüz dilinde çeviri dosyası yoksa metinler ham `##anahtar##` yerine İngilizce görünür.
- **Harici bağımlılık yok** — Yalnızca OJS yerleşik API'lerini ve standart tarayıcı API'lerini kullanır.
- **Çok dilli** — İngilizce ve Türkçe çevirilerle birlikte gelir.

## Gereksinimler

- OJS 3.3.0 veya üzeri
- PHP 7.4 veya üzeri

## Kurulum

### Yükleme ile (Önerilen)

1. [Releases](../../releases) sayfasından en son `.tar.gz` sürümünü indirin.
2. OJS'de **Ayarlar > Web Sitesi > Eklentiler > Yeni Eklenti Yükle** bölümüne gidin.
3. `.tar.gz` dosyasını yükleyin ve kurulumu onaylayın.
4. **Genel Eklentiler** altında eklentiyi etkinleştirin.

### Manuel Kurulum

1. Eklenti dosyalarını OJS kurulumunuzdaki `plugins/generic/requiredFiles/` klasörüne çıkarın.
2. **Ayarlar > Web Sitesi > Eklentiler** bölümüne gidin.
3. Genel Eklentiler altında "Zorunlu Gönderi Dosyaları"nı bulun ve etkinleştirin.

## Yapılandırma

1. Eklentiyi etkinleştirdikten sonra eklenti adının yanındaki **Ayarlar** düğmesine tıklayın.
2. Gönderi sırasında zorunlu olması gereken makale bileşen türlerini seçin.
3. **Kaydet**'e tıklayın.

> **Not:** Ayarlarda listelenen bileşen türleri **İş Akışı > Gönderi > Bileşenler** altında yönetilir. Bu eklentiyi yapılandırmadan önce bileşen türlerini eklemek veya düzenlemek için o bölümü kullanın.

## Sorun Giderme

**Yükseltme sonrası yeni veya değişen metinler eski hâliyle ya da `##anahtar##` olarak görünüyorsa:**
OJS önbelleğini temizleyin (**Yönetim > Şablon Önbelleğini Temizle**) veya `cache/fc-locale-*.php` dosyalarını silin. Eklenti otomatik önbellek yenileme içerir, ancak nadir durumlarda (örneğin sürüm düşürüp aynı paketi yeniden kurma) elle temizleme gerekebilir.

## Lisans

Bu eklenti GNU Genel Kamu Lisansı v3.0 ile lisanslanmıştır. Detaylar için [LICENSE](LICENSE) dosyasına bakın.
