# 🌊 Ruhunun İskelesi

> **Kendine ait bir köşe.** Kısa notlar, fotoğraflar ve küçük mutluluklar için sakin, sade bir sosyal paylaşım platformu.

Ruhunun İskelesi, hız ve gürültü yerine **huzur ve özen** üzerine kurulmuş bir sosyal paylaşım arayüzüdür. Beğeni yarışı yok, kalabalık yok. Sadece kendini ifade etmek için ayrılmış yumuşak bir alan var.

## ✨ Özellikler

- **Paylaşım akışı:** Yazı ve fotoğraflı gönderiler, "En yeni" ve "Öne çıkan" filtreleri
- **Ruh hâli seçimi:** Her paylaşıma 😌 Huzurlu, 🌧️ Düşünceli, ✨ Umutlu gibi bir ruh hâli ekleyebilirsin
- **Akıllı etiketler:** Yazdığın `#etiketler` otomatik tanınır, tıklayınca o etikete ait gönderiler listelenir
- **Etkileşim:** Beğeni, yorum ve paylaşım (metin kopyalama)
- **Keşfet ve Beğendiklerim:** Farklı görünümler arasında hızlı geçiş
- **Arama:** Gönderi metni, kullanıcı adı ve etiket içinde Türkçe karakter duyarlı arama
- **Kişiler:** 20 örnek kullanıcı, hikâye şeridi ve takip sistemi
- **Günün sorusu:** Yazmaya başlamana yardım eden ilham kartı
- **Açık/koyu tema:** Tercihin hatırlanır, cihaz temasına otomatik uyum sağlar
- **Duyarlı tasarım:** Masaüstü, tablet ve mobilde sorunsuz çalışır
- **Erişilebilirlik:** Klavye odak göstergeleri, `aria` etiketleri, azaltılmış hareket (`prefers-reduced-motion`) desteği

## 🛠️ Kullanılan Teknolojiler

| Katman | Teknoloji |
|---|---|
| Yapı | HTML5 |
| Stil | CSS3 (CSS değişkenleri, Grid, Flexbox, animasyonlar) |
| Davranış | Saf (vanilla) JavaScript, framework yok |
| Veri | Tarayıcıda `localStorage` |
| Yazı tipleri | Playfair Display, DM Sans (Google Fonts) |

Bağımlılık veya derleme adımı yoktur.

## 🚀 Kurulum

```bash
git clone https://github.com/kullanici-adin/ruhunun-iskelesi.git
cd ruhunun-iskelesi
```

Ardından `index.html` dosyasını tarayıcında aç. Hepsi bu kadar.

## 📁 Proje Yapısı

```
ruhunun-iskelesi/
├── index.html   # Sayfa iskeleti
├── style.css    # Tasarım, animasyonlar ve koyu tema
└── script.js    # Gönderi, yorum, arama ve tema mantığı
```

## 🔒 Güvenlik Notu

Kullanıcı içeriği ekrana basılmadan önce `escapeHTML` ile temizlenir. Böylece kötü niyetli kod (XSS) çalıştırılamaz.

## ⚠️ Kapsam

Bu proje bir **ön yüz prototipidir**. Veriler yalnızca kendi tarayıcında saklanır, sunucu veya gerçek kullanıcı hesabı yoktur.

## 🗺️ Yol Haritası

- [ ] Gerçek kullanıcı girişi ve sunucu desteği
- [ ] Profil sayfası tasarımı
- [ ] Gönderi kaydetme ve koleksiyonlar
- [ ] Bildirimler
- [ ] Çoklu dil desteği

## 📄 Lisans

MIT © 2026 Ruhunun İskelesi
