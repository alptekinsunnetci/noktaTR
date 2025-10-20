# noktaTR
Türkçe Web Geliştirme Dilidir.
Eğlenme amacıyla geliştirilmektedir.

# noktaTR - Türkçe Tabanlı Sunucu Betikleme Dili

noktaTR, Türkçe sözdizimi ile yazılan bir sunucu taraflı betikleme dilidir. Go dilinde implement edilmiştir.

## Özellikler

 **Türkçe Sözdizimi**: Kodlarınızı Türkçe yazın
 **HTTP Sunucusu**: Dahili web sunucusu
 **Koşul İfadeleri**: `eger`, `ise`, `son` yapıları
 **GET Parametreleri**: Form verilerini kolayca okuyun
 **String Concatenation**: `+` operatörü ile string birleştirme
 **Tarih/Saat Fonksiyonları**: `Simdi()`, `Tarih()` fonksiyonları
 **HTML Çıktısı**: `yanit.Yaz()` ile HTML üretin
 **Content-Type**: `yanit.IcerikTuru()` ile MIME türü ayarlayın
 **Statik Dosya Desteği**: HTML, CSS, JS dosyalarını sunun

## Kurulum

### Gereksinimler
- Windows/Linux/macOS

### Kurulum Adımları

**Sunucuyu başlatın:**
```bash
.\noktaTR.exe ana.tr
```

## Konfigürasyon

`ana.tr` dosyası ile sunucu ayarlarını yapılandırın:

```tr
# noktaTR Sunucu Konfigürasyonu
port = 8080
dizin = "web"
varsayilan_dokuman = "index.tr"
gzip = true
```

### Konfigürasyon Parametreleri

| Parametre | Açıklama | Varsayılan |
|-----------|----------|------------|
| `port` | Sunucu portu | 8080 |
| `dizin` | Web dosyalarının bulunduğu dizin | web |
| `varsayilan_dokuman` | Ana sayfa dosyası | index.tr |
| `gzip` | Sıkıştırma aktif mi | true |

## Temel Kullanım

### 1. İlk .tr Dosyanızı Oluşturun

`web/merhaba.tr` dosyası oluşturun:

```tr
yanit.IcerikTuru("text/html; charset=utf-8")
yanit.Yaz("<h1>Merhaba Dünya!</h1>")
yanit.Yaz("<p>noktaTR ile yazıldı.</p>")
```

### 2. Tarayıcıda Açın

```
http://localhost:8080/merhaba.tr
```

## Dil Sözdizimi

### Değişken Atama

```tr
ad = "Alp"
yas = 36
aktif = true
```

### String Concatenation

```tr
mesaj = "Merhaba " + ad + "!"
yanit.Yaz("<h1>" + mesaj + "</h1>")
```

### Koşul İfadeleri

```tr
eger (ad = "") ise
    ad = "Ziyaretçi"
son

eger (yas >= 18) ise
    yanit.Yaz("<p>Yetişkin kullanıcı</p>")
son
```

### GET Parametreleri

```tr
ad = istek.SorguParam("ad")
yas = istek.SorguParam("yas")

eger (ad != "") ise
    yanit.Yaz("<h1>Merhaba, " + ad + "!</h1>")
son
```

### Tarih ve Saat

```tr
yanit.Yaz("<p>Şu an: " + Simdi() + "</p>")
yanit.Yaz("<p>Bugün: " + Tarih() + "</p>")
```

## HTTP Nesneleri

### Yanit (Response)

```tr
# Content-Type ayarla
yanit.IcerikTuru("text/html; charset=utf-8")

# HTML çıktısı üret
yanit.Yaz("<h1>Başlık</h1>")
yanit.Yaz("<p>Paragraf</p>")
```

### İstek (Request)

```tr
# GET parametrelerini oku
ad = istek.SorguParam("ad")
email = istek.SorguParam("email")

# POST verilerini oku (gelecekte)
# ad = istek.PostParam("ad")
```

### Sunucu (Server)

```tr
# Sunucu bilgileri
yanit.Yaz("<p>Sunucu: " + sunucu.Ad + "</p>")
yanit.Yaz("<p>Port: " + sunucu.Port + "</p>")
```


## 🎯 Örnek Projeler

### 1. Basit Kişisel Tanıtım Sayfası

`web/tanitim.tr`:

```tr
yanit.IcerikTuru("text/html; charset=utf-8")

ad = istek.SorguParam("ad")
eger (ad = "") ise
    ad = "Ziyaretçi"
son

yanit.Yaz("<!DOCTYPE html>")
yanit.Yaz("<html><head><title>Tanıtım</title></head>")
yanit.Yaz("<body>")
yanit.Yaz("<h1>Merhaba, " + ad + "!</h1>")
yanit.Yaz("<p>Bugün: " + Tarih() + "</p>")
yanit.Yaz("<p>Saat: " + Simdi() + "</p>")
yanit.Yaz("</body></html>")
```

### 2. Basit Form İşleme

`web/form.tr`:

```tr
yanit.IcerikTuru("text/html; charset=utf-8")

ad = istek.SorguParam("ad")
email = istek.SorguParam("email")

yanit.Yaz("<!DOCTYPE html>")
yanit.Yaz("<html><head><title>Form</title></head>")
yanit.Yaz("<body>")

eger (ad != "" && email != "") ise
    yanit.Yaz("<h1>Teşekkürler!</h1>")
    yanit.Yaz("<p>Adınız: " + ad + "</p>")
    yanit.Yaz("<p>E-posta: " + email + "</p>")
degilse
    yanit.Yaz("<h1>Form</h1>")
    yanit.Yaz("<form method='get'>")
    yanit.Yaz("<input type='text' name='ad' placeholder='Adınız'>")
    yanit.Yaz("<input type='email' name='email' placeholder='E-posta'>")
    yanit.Yaz("<button type='submit'>Gönder</button>")
    yanit.Yaz("</form>")
son

yanit.Yaz("</body></html>")
```

### 3. Dinamik İçerik Listesi

`web/urunler.tr`:

```tr
yanit.IcerikTuru("text/html; charset=utf-8")

yanit.Yaz("<!DOCTYPE html>")
yanit.Yaz("<html><head><title>Ürünler</title></head>")
yanit.Yaz("<body>")
yanit.Yaz("<h1>Ürün Listesi</h1>")

urunler = ["Laptop", "Telefon", "Tablet", "Kulaklık"]

dongu i = 1 icin 4
    yanit.Yaz("<div>")
    yanit.Yaz("<h3>" + urunler[i] + "</h3>")
    yanit.Yaz("<p>Ürün kodu: " + i + "</p>")
    yanit.Yaz("</div>")
son

yanit.Yaz("</body></html>")
```

## 🔍 Debug ve Hata Ayıklama

### Konsol Çıktısı

Sunucu çalışırken konsol çıktısında şu bilgileri görebilirsiniz:

```
Sunucu 0.0.0.0:8080 adresinde çalışıyor
Kök dizin: web
Öncelik: statik > .tr > index.tr > index.html > 404
İstek yolu: /merhaba.tr
Betik dosyası bulundu: web/merhaba.tr
Betik çalıştırılıyor: web/merhaba.tr
Değişken atandı: ad = Alp
Koşul kontrol edildi: ad = "" -> false
Yazıldı: <h1>Merhaba, Alp!</h1>
```

### Yaygın Hatalar

1. **404 Hatası**: Dosya yolu yanlış veya dosya yok
2. **500 Hatası**: Kod sözdizimi hatası
3. **Port Kullanımda**: Başka bir uygulama 8080 portunu kullanıyor


## Lisans

Bu proje MIT lisansı altında lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.


**noktaTR ile kodlamaya başlayın! 🇹🇷**

```tr
yanit.Yaz("<h1>Türkçe kodlama zamanı!</h1>")
```
