# Frontend Assessment

## 📋 Giriş

Merhaba,

Bu değerlendirme, işe alım sürecindeki adayların teknik becerilerini, problem çözme kabiliyetlerini ve yazılım geliştirme yaklaşımlarını daha iyi anlayabilmek amacıyla hazırlanmıştır.

Belirtilen süre içerisinde aşağıda kapsamı verilen projeyi tamamlamanızı ve çalışmanızı bize en iyi şekilde yansıtacak biçimde teslim etmenizi rica ediyoruz.

---

## 🎯 Senaryo

Fake Store API kullanılarak geliştirilecek bu projede, ürün listeleme, detay sayfaları oluşturmanız ve sepet yapısı kurmanız beklenmektedir.

---

## 🔧 Beklenen Özellikler

### 1. Listeleme Sayfası

#### ➤ Görünüm

- Desktop: Her satırda 4 ürün
- Mobil: Ürünler alt alta sıralanmalı

#### ➤ Her Ürün Kartında

- Ürün görseli
- Başlık
- Puan
- Fiyat

#### ➤ Pagination

- Sayfa başına 10 ürün
- API: `https://fakestoreapi.com/products?limit=${limit}&offset=${offset}`

#### ➤ Sıralama ve Filtreleme

- Fiyata göre artan/azalan sıralama
- Kategoriye göre filtreleme
- Fiyat aralığına göre filtreleme
- Tüm filtreler URL parametreleri üzerinden yönetilmeli

#### ➤ Arama

- Ürün başlığına göre arama

---

### 2. Ürün Detay Sayfası

#### ➤ İçerik

- Görsel
- Başlık
- Açıklama
- Puan
- Fiyat
- https://fakestoreapi.com/products/${id} endpointine istek atılmalıdır.

---

### 3. Sepet

#### ➤ Beklenen Özellikler

- “Sepete Ekle” butonu
- Sepet context ile yönetilmeli
- Sepet verileri `localStorage`'da saklanmalı
- Header’da toplam ürün sayısı gösterilmeli

---

## 💻 Teknik Gereksinimler

- NextJS App Directory yapısı
- React Functional Components
- TypeScript
- Styled Components (media query ile responsive yapı)
- Meta tag'ler:
  - `title` → Ürün başlığı
  - `description` → Ürün açıklaması
- Tüm API istekleri server-side yapılmalı

---

## 🧪 Test & Kalite

- **Unit Test:** En az %60 coverage (`Jest`)
- `npm run test:coverage` çıktısı README'de paylaşılmalı

---

## 🧩 Ekstra Özellikler (Zorunlu değil)

- [ ] Çoklu dil desteği (`i18n`) – TR & EN
- [ ] Tema desteği (dark/light mode)
- [ ] `next/image` kullanılarak lazy load + optimize görseller
- [ ] Lighthouse skorları paylaşımı (90+ puan hedeflenmeli)

---

## 📁 Klasör Yapısı & Tasarım

- Atomic Design prensiplerine göre komponent ayrımı
- `components/atoms`, `components/molecules`, `components/organisms` klasör yapısı
- Context yapıları `contexts/` altında

---

## 📘 README.md İçeriği

- Proje kurulumu ve çalıştırma yönergeleri
- Kullanılan teknolojiler
- Atomic yapının örnekle açıklanması
- Test coverage komutu ve sonuç çıktısı
- Varsa Lighthouse skoru

---

## 🔀 Git Kuralları

- `main`, `development` branch yapısı
- Commit mesajlarında açıklayıcı kısa başlık kullanımı
- `git tag` ile versiyonlamaya dikkat edilmesi
- Commitlerin düzenli, adım adım ilerlemesi beklenmektedir

---

## ✅ Teslim

Çalışmayı kişisel Git repository'nize push'ladıktan sonra repo linkini bizimle paylaşınız.

---

## ❓ Sorularınız

Her türlü soru için: **github@setur.com.tr**

---

## ⚖️ Lisans

Bu proje, **Apache 2.0** lisansıyla lisanslanmıştır.

