<img src="docs/color-reveal.svg" width="100%" alt="Color Reveal · Blender 5.1.2 · Add-on 4.12.2" />

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Eklentiyi indir](https://github.com/barismsi/barismsi-color-reveal/raw/refs/heads/main/barismsi_color_reveal_addon.zip) &nbsp; · &nbsp; [Kaynak kodu](src/barismsi_color_reveal/__init__.py)

**Color Reveal** ile siyah beyaz bir sahnede yalnızca karakteri renkli bırakabilir veya hareket eden bir küpün içindeki yüzeylere renk verebilirsin. Eklenti, Blender’ın Compositor bölümünde kamera ayarlarını, nesne maskelerini ve kontrol küplerini birlikte kullanır.

## Öncesi ve sonrası

| Orijinal sahne | Color Reveal |
| :---: | :---: |
| ![Turkuaz, turuncu ve mor robotlar](docs/original.jpg) | ![Ortadaki robot ve zeminin bir bölümü renkli kaldı](docs/volume.jpg) |

Turuncu robotun etrafına tek bir kontrol küpü yerleştirdim. Zeminin bir bölümü de küpün içinde kaldığı için mavi görünüyor. Yalnızca robotu renkli tutmak istersen küp yerine robotu seçip **Secilenleri Renkli Tut** düğmesini kullan.

*Eklenti Blender 5.1.2 için hazırlandı. Bu örnekte tek küple renk verme işlemi Blender 5.2.2 LTS ve Cycles ile denendi.*

## Kurulum

1. Sahnenin yedeğini al ve devam eden renderı durdur.
2. [Eklenti ZIP dosyasını indir](https://github.com/barismsi/barismsi-color-reveal/raw/refs/heads/main/barismsi_color_reveal_addon.zip). Dosyayı açmadan kullan. GitHub’ın **Code → Download ZIP** seçeneği tüm repoyu indirir.
3. Blender’da **Edit → Preferences → Add-ons → Install from Disk** yolunu izle ve `barismsi_color_reveal_addon.zip` dosyasını seç.
4. **barismsi Color Reveal** eklentisini etkinleştir. 3D Viewport’ta **N** tuşuna bas. **Renk Efekti** panelinde **Surum 4.12.2** yazdığını kontrol et.

Eski bir sürümden geçiyorsan önce onu kaldır, Blender’ı tamamen kapatıp aç ve yeni paketi yükle. Render başlamadan önce bir kez **Cycles Renderini Yenile** düğmesine bas.

## Örnek sahneyi dene

1. Aktif bir kamera belirle. **Shift + A → Mesh → Cube** ile renkli kalmasını istediğin yüzeyleri içine alan bir küp ekle.
2. Yalnızca kontrol küpünü seç. **Renk Efekti → Secili Kupleri Renkli Alan Yap** düğmesine bas. Küp otomatik olarak gizlenir.
3. **Kupleri Goster** ile küpü tekrar seç. **G** ile taşı, **R** ile döndür, **S** ile boyutlandır. Ardından **Kupleri Gizle** düğmesine bas.
4. Bir kare render al. Kamerayı hareket ettirip tekrar dene. Renkli bölge sahnedeki konumunu korur.

## Hangi aracı kullanmalıyım?

| Hedef | Araç | Sonuç |
| --- | --- | --- |
| Bir bölgeyi renkli bırakmak | `Renkli Alan` | Küpün içindeki görünür yüzeyler renkli kalır. |
| Renkli bir alanı griye çevirmek | `Renksiz Alan` | Renkli kamerada bile küpün içi gri olur. |
| Hareket eden karakteri renkli tutmak | `Secilenleri Renkli Tut` | Nesne maskesi karakteri takip eder ve küplerden önceliklidir. |
| Kamera değişince rengi değiştirmek | `Normal` · `Renkli` · `Renksiz` | Aktif kamera temel görüntüyü belirler. Renksiz kamerada renkli küpler ve seçili nesneler hâlâ çalışır. |

Yumuşak bir geçiş için renk miktarını iki farklı karede `0` ve `1` olarak anahtarla. Bu sürümde en fazla **32 kontrol küpü** ve **64 bağımsız nesne grubu** kullanılabilir.

## Sorun giderme

- **Görüntünün tamamı gri.** Küpün renk miktarını ve nesnenin görünür yüzeylerini gerçekten içine aldığını kontrol et. Kamerayla nesne arasında duran bir küp arkadaki yüzeyi etkilemez.
- **Küp kayboldu.** Kurulumdan sonra kontrol küpü gizlenir. **Kupleri Goster** düğmesine bas.
- **Render sırasında arayüz kilitleniyor.** Eklenti **Lock Interface** ayarını açar. Ayarı açık bırak ve değişiklikleri render bittikten sonra yap.

[Kaynak dosyası](src/barismsi_color_reveal/__init__.py) ile [kurulum paketindeki](barismsi_color_reveal_addon.zip) Python dosyası aynıdır. Ayrıntılı sürüm notları paketteki `README_TR.md` dosyasında bulunur.

[Sorun bildir](https://github.com/barismsi/barismsi-color-reveal/issues) &nbsp; · &nbsp; [Diğer projeler](https://github.com/barismsi)
