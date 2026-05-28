# Aylık Bütçe Takip Aracı

Kategori bazlı harcama yönetimi, pasta grafik görselleştirmesi ve bütçe aşımı uyarıları içeren, saf HTML/CSS/JavaScript ile geliştirilmiş tarayıcı tabanlı bir kişisel finans aracı.

---

## Ekran Görüntüsü

![](/monthly_budget_tracker/assets/Ekran%20Resmi%202026-05-28%2017.24.45.png)

![](/monthly_budget_tracker/assets/Ekran%20Resmi%202026-05-28%2017.24.55.png)

---

## Özellikler

- **9 harcama kategorisi** — Market, Kira/Konut, Ulaşım, Sağlık, Eğitim, Eğlence, Giyim, Faturalar, Diğer
- **Kategori bütçesi tanımlama** — Her kategori için aylık bütçe limiti belirleyebilirsiniz
- **Harcama ekleme ve silme** — Açıklama, kategori ve tutar girerek harcama ekleyin; tek tıkla silin
- **Pasta (halka) grafik** — Harcamalar anında pasta grafiğine yansır, yüzdeler görüntülenir
- **İlerleme çubukları** — Her kategorinin bütçesine oranla nerede olduğunu gösterir
- **Uyarı sistemi:**
  - 🟡 Bütçenin **%90'ına** ulaşınca sarı uyarı
  - 🔴 Bütçe **aşıldığında** kırmızı uyarı + aşım miktarı
- **Özet kartlar** — Toplam bütçe, toplam harcama ve kalan tutar üst kısımda gösterilir
- **Ay seçici** — Hangi ay için takip yaptığınızı belirleyebilirsiniz
- **Karanlık mod desteği** — Sistem temasına göre otomatik uyum

---

## Kullanım

### 1. Ay seçin

Sağ üstteki ay seçiciden takip etmek istediğiniz ayı belirleyin.

### 2. Kategori bütçelerini girin

"Kategori Bütçeleri" bölümünde her kategorinin yanındaki alana o ay için ayırdığınız bütçeyi yazın.

### 3. Harcama ekleyin

"Harcama Ekle" bölümüne:

- Açıklama (örn. _Migros alışverişi_)
- Kategori seçimi
- Tutar

girerek **Ekle** butonuna basın.

### 4. Dağılımı takip edin

Harcamalarınız eklendikçe:

- Pasta grafik otomatik güncellenir
- İlerleme çubukları bütçeye oranı gösterir
- Üst kartlar toplam/kalan tutarı yansıtır
- Bütçeye yaklaştığınızda veya aştığınızda uyarı alırsınız

---

## Dosya Yapısı

```
butce-takip/
├── index.html        # Tek dosya uygulama (HTML + CSS + JS)
└── README.md         # Bu dosya
```

---

## Kullanılan Teknolojiler

| Teknoloji                                  | Kullanım Amacı             |
| ------------------------------------------ | -------------------------- |
| HTML5                                      | Yapı                       |
| CSS3 (CSS Variables)                       | Stil, karanlık mod desteği |
| Vanilla JavaScript                         | Uygulama mantığı           |
| [Chart.js 4.4.1](https://www.chartjs.org/) | Pasta/halka grafik         |
| [Tabler Icons](https://tabler.io/icons)    | Arayüz ikonları            |

---

## Kategoriler ve Renkler

| Kategori        | Renk      |
| --------------- | --------- |
| 🟢 Market       | `#1D9E75` |
| 🔵 Kira / Konut | `#378ADD` |
| 🟡 Ulaşım       | `#BA7517` |
| 🩷 Sağlık       | `#D4537E` |
| 🟣 Eğitim       | `#7F77DD` |
| 🟠 Eğlence      | `#D85A30` |
| 💚 Giyim        | `#639922` |
| ⚪ Faturalar    | `#888780` |
| 🟤 Diğer        | `#534AB7` |

---

## Uyarı Sistemi Detayı

| Durum                                  | Uyarı Türü                   | Renk |
| -------------------------------------- | ---------------------------- | ---- |
| Harcama, bütçenin %90'ına ulaştı       | Sarı uyarı                   | 🟡   |
| Harcama, bütçeyi aştı                  | Kırmızı uyarı + aşım miktarı | 🔴   |
| Toplam kalan bütçenin %10'unun altında | Kalan tutar kırmızıya döner  | 🔴   |

---

## Gizlilik

Tüm veriler yalnızca tarayıcı belleğinde tutulur. Hiçbir sunucuya gönderilmez. Sayfa yenilendiğinde veriler sıfırlanır.

> Kalıcı veri saklama için `localStorage` entegrasyonu veya CSV dışa aktarma özelliği ilerleyen sürümlerde eklenebilir.

---

## 🗺️ Yol Haritası

- [ ] `localStorage` ile veri kalıcılığı
- [ ] CSV / JSON dışa aktarma
- [ ] Aylık karşılaştırma grafikleri
- [ ] Tekrarlayan harcama tanımlama
- [ ] Çoklu para birimi desteği
- [ ] PWA (Progressive Web App) desteği

---

<p align="center">
  <sub>Kişisel finans yönetimini kolaylaştırmak için ❤️ ile yapıldı</sub>
</p>
