# Atölye Günlüğü

Koray'ın kişisel blogu — ahşap işçiliği, el emeği ve karakter üzerine yazılar.
Bağımlılığı olmayan, düz **HTML + CSS** statik site. Build adımı yok; dosyaları
tarayıcıda açman yeterli.

## Dosya yapısı

```
index.html            Ana sayfa (hero + son yazılar + hakkımda şeridi)
blog.html             Tüm yazıların listesi
about.html            Hakkımda sayfası
post-tezgah.html      Örnek yazı — "İlk Çalışma Tezgahını Kurmak"
post-el-emegi.html    Örnek yazı — "El Emeğinin Erdemi"
post-keski-bileme.html Örnek yazı — "Keskini Doğru Bilemek"
style.css             Tüm sitenin paylaşılan stili (renkler/fontlar :root içinde)
assets/               Görseller (şimdilik placeholder tractor-old.jpeg)
```

## Yerelde önizleme

Dosyaya çift tıklayıp açabilirsin ama en sağlıklısı küçük bir sunucu çalıştırmak:

```bash
python3 -m http.server 8000
# Tarayıcıda: http://localhost:8000/
```

## Yeni yazı eklemek

1. Bir `post-*.html` dosyasını kopyala (örn. `post-tezgah.html`).
2. Yeni dosyaya anlamlı bir ad ver (örn. `post-yeni-yazi.html`).
3. Başlık, tarih, kategori ve `article-body` içeriğini değiştir.
4. `blog.html` ve `index.html` içine yazının kartını ekle (mevcut bir
   `<article class="post-card">` bloğunu kopyalayıp linkleri güncelle).

## Özelleştirme

- **Renkler ve fontlar:** `style.css` dosyasının en üstündeki `:root` bloğunda.
- **Görseller:** `assets/` klasörüne kendi fotoğraflarını koy; HTML'deki
  `<!-- TODO ... -->` notları nereyi değiştireceğini gösterir.
- **İçerik dili:** Markup sade ve semantik; metinleri değiştirerek kolayca
  İngilizceye çevirebilirsin.
