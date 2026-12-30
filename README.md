# Repobrary

Bulduğun araçları, repoları ve notları tek yerde tutan, çevrimdışı çalışan Windows arşiv uygulaması. Her kayıt kalıcı bir `#ID` alır; arama, karşılaştırma ve eleme kararları bu numara üzerinden yürür. İstersen arşivini Claude'un okuyabileceği küçük Markdown dosyaları olarak da dışa aktarır.

![Repobrary kütüphane ekranı, örnek kayıtlarla](assets/preview.png)

Arayüz Türkçedir. Windows 10 veya 11, 64 bit gerekir.

## İndir

**[Repobrary-Tasinabilir-1.2.3.exe](https://github.com/Laconleth/repobrary/releases/tag/v1.2.3)** dosyasını v1.2.3 sürüm sayfasından indir. Tek dosyadır; kurulum ve yönetici izni istemez, çift tıkla açılır.

## Neler yapar

- **Kütüphane:** Kayıtları ara, süz ve "kontrol edildi" diye işaretle.
- **Kıyaslama Masası:** Aynı işi yapan araçları yan yana koy, kazananı seç.
- **Eleme:** Vazgeçtiğin aracı gerekçesiyle ele. Aynı aracı sonradan yeniden eklemeye kalkarsan uygulama gerekçeyi gösterip uyarır.
- **Kurulu & Aktif:** Kayıtlarından hangilerinin bilgisayarında kurulu göründüğünü gör.
- **Projeler:** Claude skill'lerini bir depoda tut, istediğin projede tek düğmeyle aç veya kapat.

## İlk açılış

İlk açılışta kütüphane boştur. Bir bölüm ve bir modül ekle, sonra "Yeni kayıt" sekmesinden kayıt gir veya şablondaki metni yapıştır.

## Windows "bilgisayarınızı korudu" derse

Uygulama kod imzası taşımadığı için Windows SmartScreen ilk açılışta mavi bir uyarı gösterir. Bu, dosyanın zararlı bulunduğu anlamına gelmez; yayımcının Windows tarafından tanınmadığını söyler.

1. Uyarıda **Ek bilgi** yazısına tıkla.
2. **Yine de çalıştır** düğmesine bas.

Dosyayı yalnızca bu reponun sürüm sayfasından indir. İndirdiğinin buradakiyle aynı olduğunu PowerShell'de denetleyebilirsin:

```powershell
Get-FileHash .\Repobrary-Tasinabilir-1.2.3.exe
```

| Dosya | SHA-256 |
|---|---|
| `Repobrary-Tasinabilir-1.2.3.exe` | `0704c5c4212053c3e5be3a9472a30f8c057a47bf4629bd072db19f429decc82e` |

Değer aynı değilse dosyayı çalıştırma.

## Arşivin nerede durur

Varsayılan yer `%APPDATA%\Repobrary` klasörüdür. Dosya gezgininin adres çubuğuna bunu yazarak açabilirsin.

**Taşınabilir kullanım:** `.exe` dosyasının yanına `data` adında boş bir klasör aç. Uygulama arşivi artık orada tutar; ikisini birlikte USB belleğe veya başka bilgisayara taşıyabilirsin. Daha önce `%APPDATA%` altında kayıt girdiysen onlar kendiliğinden taşınmaz: önce yedek al, sonra yeni yerde geri yükle.

## Yedek

"Yedek ve dışa aktarım" penceresindeki **Yedek al** düğmesi, geri yüklenebilir `arsiv-data.json` ile okunabilir `arsiv-full.md` dosyasını yazar. Yedek klasörünü değiştirebilirsin. Geri yüklemeden önce yedek denetlenir, özeti gösterilir ve o anki arşivin kopyası alınır.

## Gizlilik

- Uygulama internete bağlanmaz; hesap, kullanım ölçümü ve otomatik güncelleme yoktur. Kayıttaki bir adrese tıklarsan varsayılan tarayıcında açılır.
- "Kurulu & Aktif" ekranı; Claude araçlarının, npm ve winget paketlerinin ve Windows'un kurulu program listesinin yalnızca adlarını okur. Bu tarama her açılışta bilgisayarının içinde yapılır. Komut, ortam değişkeni ve token değerlerini saklamaz.
- **Projeler** ekranı, Claude'un bilgisayarındaki ayar dosyasında adı geçen proje klasörlerini öneri olarak listeler; sen eklemeden hiçbirine dokunmaz. Bir skill'i açınca projenin `.claude\skills` klasörüne (her projede açarsan `%USERPROFILE%\.claude\skills` altına) kopyalar, kapatınca kendi koyduğu kopyayı Geri Dönüşüm Kutusu'na taşır. Elle koyduğun skill'in yerini ancak sen **Depoya al** dersen değiştirir.
- **Claude'a Kurdurt** ve **Claude'a Danış** yalnızca panoya metin kopyalar.
- **Kaldır** düğmesi yalnızca onayından sonra çalışır ve ne yapacağını önceden aynen gösterir.

## Güncelleme ve kaldırma

Güncellemek için yeni sürümü indirip eskisinin yerine koy; arşivin yerinde kalır. Yeni sürüm arşivi ilk açışında önce bir kopyasını alır (`backup\anlik`). Yükseltilen arşiv eski sürümle açılmaz.

Kaldırmak için `.exe` dosyasını silmen yeterli. Arşivini de silmek istersen `%APPDATA%\Repobrary` klasörünü veya `.exe` yanındaki `data` klasörünü sil.

## Lisans

Repobrary kapalı kaynaktır. İçindeki açık kaynak bileşenlerin lisansları:

- [LISANSLAR.txt](licenses/LISANSLAR.txt): uygulamanın kullandığı kitaplıklar
- [LICENSE.electron.txt](licenses/LICENSE.electron.txt): Electron
- [LICENSES.chromium.html](licenses/LICENSES.chromium.html): Chromium ve bileşenleri
