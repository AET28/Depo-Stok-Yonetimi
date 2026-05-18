# Warehouse & Stock Dashboard - Depo ve Stok Yönetimi Sistemi

Depodaki ürünlerin anlık stok durumlarının takip edilebildiği, yeni ürün girişlerinin yapılabildiği ve hızlı stok güncelleme işlemlerinin yürütülebildiği modern ve minimalist bir masaüstü envanter otomasyonudur. Python'ın Tkinter kütüphanesi üzerinde özelleştirilmiş bir koyu tema (#091410) ve Nesne Yönelimli Programlama (OOP) prensipleri kullanılarak geliştirilmiştir.

---

### 🚀 Teknolojiler

* **Python 3** - Temel programlama dili
* **Tkinter** - Dahili masaüstü GUI (Grafik Kullanıcı Arayüzü) kütüphanesi
* **OOP (Object-Oriented Programming)** - Nesne yönelimli mimari ve veri yönetimi

---

### 📂 Proje Yapısı

```text
depo_stok_yonetimi/
├── backend.py                       # Veri modelleri, CRUD ve stok iş mantığı
└── frontend.py                      # Tkinter arayüz bileşenleri, dashboard ve pencereler

🧠 Ana Sınıflar ve Modeller
📦 Ürün (backend.py -> Urun)

    Özellikler: urun_id, ad, stok, fiyat

    Metodlar: stok_arttir(miktar), stok_azalt(miktar) (Stok kontrol validasyonlu)

📝 Siparis (backend.py -> Siparis)

    Özellikler: siparis_id (Otomatik artan sayaç), urun, adet, toplam_tutar

⚙️ Depo Yönetimi (backend.py -> DepoYonetimi)

    Özellikler: urunler (Ürünleri ID tabanlı tutan sözlük yapısı)

    Metodlar: get_all_urunler(), get_urun_by_id(urun_id), urun_ekle(ad, stok, fiyat), satis_yap(urun_id, miktar), stok_ekle(urun_id, miktar)

✨ Temel Özellikler

    Envanter Kontrol Paneli (Dashboard): Depodaki tüm ürünlerin ad, anlık stok miktarı ve birim fiyat bilgilerini hizalanmış bir düzenle dinamik olarak listeler.

    Hızlı Stok İşlemleri: Listedeki seçili üründen tek tıkla 1 adet düşülmesini (Satış) veya ürüne hızlıca 5 adet stok eklenmesini sağlayan senkronize buton yapısı.

    Yeni Ürün Girişi (Modal): Ana pencereyi engellemeden açılan alt pencere (Toplevel) aracılığıyla ad, stok ve fiyat validasyonları yapılarak sisteme dinamik olarak yeni ürün ekleme desteği.

    Güvenli Stok Kontrolü (Rollback / Validation): Stok miktarı sıfırın altına düşmeye çalışıldığında sistemin satışı engelleyerek kullanıcıyı uyarmasını sağlayan atomik kontrol yapısı.

    Mat Yeşil Tasarım Dil: Derin koyu yeşil (#091410), kart rengi (#11221a) ve canlı yeşil vurgu (#2ecc71) renk paletine oturan, özel yazı tipleriyle desteklenmiş modern "dashboard" arayüzü.

🛠️ Kurulum ve Çalıştırma

Proje herhangi bir harici kütüphane bağımlılığı (pip dependency) gerektirmeden, doğrudan Python'ın standart kütüphaneleriyle çalışabilecek şekilde tasarlanmıştır.

Sistemi başlatmak için terminalde şu komutu çalıştırmanız yeterlidir:
Bash

python frontend.py

🌱 Örnek Veri (Seed)

Sistem ilk kez başlatıldığında, test ve önizleme süreçlerini kolaylaştırmak adına depoya otomatik olarak şu mock veriler yüklenir:

    Elma | Stok: 50 | Fiyat: 5.5 TL

    Ekmek | Stok: 20 | Fiyat: 10.0 TL

    Süt | Stok: 15 | Fiyat: 25.0 TL

    Muz | Stok: 30 | Fiyat: 18.0 TL

    Çikolata | Stok: 45 | Fiyat: 12.0 TL

    Su | Stok: 100 | Fiyat: 5.0 TL
