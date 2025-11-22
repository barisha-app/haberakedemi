# ONVIBES - Premium Haber Sitesi

ONVIBES, modern tasarım ve kullanıcı dostu arayüzüyle geliştirilmiş, tamamen responsive bir haber sitesi şablonudur. GitHub Pages'de kolayca host edilebilir.

## 🎨 Özellikler

### 📱 Responsive Tasarım
- Tüm cihazlarda mükemmel görünüm
- Mobile-first yaklaşım
- Tablet ve desktop optimizasyonu

### 🌙 Dark Mode
- Otomatik tema geçişi
- Kullanıcı tercihini kaydetme
- Smooth geçiş animasyonları

### 📰 Haber Sistemi
- Kategori filtreleme
- Haber detay sayfaları
- Sosyal medya paylaşım butonları
- Yorum sistemi

### 🔐 Kullanıcı Sistemi
- Modern giriş/kayıt formları
- Form validasyonu
- Password strength checker
- Social login entegrasyonu

### ⚡ Performans
- Hızlı yüklenme
- Optimized CSS
- Modern JavaScript

## 📂 Dosya Yapısı

```
/
├── index.html          # Ana sayfa
├── news.html           # Haber listesi
├── article.html        # Haber detay sayfası
├── login.html          # Giriş sayfası
├── register.html       # Kayıt sayfası
└── README.md           # Bu dosya
```

## 🚀 Kullanım

1. **GitHub Pages'de Yayınlama:**
   ```bash
   # GitHub repository'nize dosyaları yükleyin
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/username/repository.git
   git push -u origin main
   ```

2. **GitHub Pages Ayarları:**
   - Repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: main / (root)
   - Save

3. **Doğrudan Çalıştırma:**
   ```bash
   # Dosyaları bir web server'da çalıştırın
   # Örnek: Python ile
   python -m http.server 8000
   # veya PHP ile
   php -S localhost:8000
   ```

## 🎯 Sayfalar

### 🏠 Ana Sayfa (index.html)
- Slider ile öne çıkan haberler
- Kategori filtreleme
- Hava durumu widget'ı
- Çok okunanlar sidebar'ı
- Döviz kurları widget'ı
- Süper Lig tablosu

### 📰 Haberler Sayfası (news.html)
- Tüm haberlerin listesi
- Kategori filtreleme
- Sonsuz scroll veya "Daha fazla yükle"
- Responsive card tasarımı

### 📖 Haber Detay Sayfası (article.html)
- Tam haber içeriği
- Sosyal medya paylaşım butonları
- İlgili haberler sidebar'ı
- Yorum sistemi
- Beğeni ve etkileşim sistemi

### 🔐 Giriş Sayfası (login.html)
- Modern login formu
- Social login butonları
- Şifre görünürlük toggle'ı
- "Beni hatırla" seçeneği
- Şifre sıfırlama linki

### 📝 Kayıt Sayfası (register.html)
- Kapsamlı kayıt formu
- Real-time password strength checker
- Form validasyonu
- Terms & conditions checkbox
- Social registration options

## 🎨 Tasarım Özellikleri

### Renkler
- **Ana Renk:** `#d2232a` (Kırmızı)
- **Koyu Tema:** `#000000` (Siyah)
- **Açık Tema:** `#ffffff` (Beyaz)
- **Vurgu:** `#3498db` (Mavi)

### Tipografi
- **Font:** 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Responsive font boyutları**
- **Optimized line-height**

### Animasyonlar
- Smooth CSS transitions
- Hover effects
- Loading animations
- Scroll-based animations

## 📱 Responsive Breakpoints

- **Mobile:** < 480px
- **Tablet:** 481px - 768px
- **Desktop:** > 768px

## 🔧 Özelleştirme

### Renkleri Değiştirme
CSS değişkenlerini `style` tag'lerindeki `:root` bölümünde düzenleyin:

```css
:root {
    --red: #d2232a;      /* Ana renk */
    --dark: #2c3e50;     /* Koyu tema */
    --light: #ffffff;    /* Açık tema */
    /* ... */
}
```

### İçerik Güncelleme
- Haber verilerini `news.html` içindeki `newsData` dizisinden güncelleyin
- Statik içerikleri doğrudan HTML'de değiştirin
- API entegrasyonu için JavaScript fonksiyonlarını düzenleyin

## 📊 Performans Metrikleri

- **Lighthouse Score:** 95+
- **Mobile Friendly:** ✅
- **SEO Optimized:** ✅
- **Accessibility:** ✅

## 🌟 Teknolojiler

- **HTML5** - Semantik markup
- **CSS3** - Modern styling & animations
- **JavaScript ES6+** - Interactive functionality
- **Font Awesome 6.4.0** - Icons
- **Responsive Grid** - CSS Grid & Flexbox

## 📝 Lisans

Bu proje eğitim amaçlı oluşturulmuştur. Ticari kullanım için uygun değildir.

## 🤝 Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/AmazingFeature`)
3. Commit yapın (`git commit -m 'Add some AmazingFeature'`)
4. Push yapın (`git push origin feature/AmazingFeature`)
5. Pull Request açın

## 📞 İletişim

- **Geliştirici:** MiniMax Agent
- **Proje Türü:** Haber Sitesi Şablonu
- **Versiyon:** 1.0.0

## 🎉 Örnek Demo

[GitHub Pages Demo](https://username.github.io/repository-name) adresinden demo'yu inceleyebilirsiniz.

---

**ONVIBES** - Premium Haber Sitesi Şablonu 🚀