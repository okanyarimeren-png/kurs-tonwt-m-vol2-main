[README (1).md](https://github.com/user-attachments/files/27948880/README.1.md)
# 🏫 Smart School System v6

Bu proje, web tabanlı bir okul yönetim sistemidir. Tek bir HTML dosyasından oluşur, herhangi bir kurulum gerektirmez, tarayıcıda direkt açılıp çalışır.

---

 İçindekiler

- [Proje Hakkında](#proje-hakkında)
- [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
- [Nasıl Çalıştırılır](#nasıl-çalıştırılır)
- [Giriş Bilgileri](#giriş-bilgileri)
- [Özellikler](#özellikler)
- [Veri Saklama](#veri-saklama)
- [AI Asistan](#ai-asistan)
- [Ekstra Notlar](#ekstra-notlar)

---
 Proje Hakkında

Bu projeyi yaparken amacım, bir okulda kullanılabilecek basit ama işlevsel bir yönetim sistemi oluşturmaktı. Sistemde 4 farklı kullanıcı tipi var: **öğrenci**, **öğretmen**, **veli** ve **admin**. Her biri farklı ekranlara erişebiliyor.

Projenin en büyük özelliği tamamen tek bir `.html` dosyası olması. Yani backend yok, veritabanı yok, npm install yok. Dosyayı indirip çift tıklarsınız, çalışır.

Veriler tarayıcının `localStorage`'ında saklanıyor, bu yüzden sayfa kapandığında bile veriler kaybolmuyor.

---

## 🛠 Kullanılan Teknolojiler

- **HTML / CSS / JavaScript** — Saf vanilla JS kullandım, hiçbir framework yok
- **CSS Variables** — Tema sistemi için kullandım (dark/light mod)
- **localStorage** — Veri kalıcılığı için
- **Google Fonts** — Sora ve JetBrains Mono fontları (sadece bu dışarıdan geliyor, geri kalan her şey yerleşik)

---

## 🚀 Nasıl Çalıştırılır

Kurulum gerektirmez. Tek yapılacak şey dosyayı tarayıcıda açmak.

```bash
# Dosyayı indirin, sonra tarayıcıda açın:
# Windows: dosyaya çift tıklayın
# macOS:   open smart_school_system_v6.html
# Linux:   xdg-open smart_school_system_v6.html
```

İnternet bağlantısı olmadan da çalışır (sadece fontlar yüklenmeyebilir, ama sistem yine de açılır).

---

## 🔑 Giriş Bilgileri

Sistem ilk açıldığında otomatik olarak örnek verilerle doluyor. Test için bu hesapları kullanabilirsiniz:

### Öğrenci / Öğretmen / Veli Girişi

| Kullanıcı Adı | Şifre | Rol |
|---|---|---|
| `ogrenci1` | `123` | Öğrenci (Ahmet Yılmaz - 10A) |
| `ogrenci2` | `123` | Öğrenci (Fatma Kaya - 10B) |
| `ogrenci3` | `123` | Öğrenci (Mehmet Demir - 11A) |
| `ogretmen1` | `123` | Öğretmen (Matematik) |
| `ogretmen2` | `123` | Öğretmen (Fen) |
| `veli1` | `123` | Veli (ogrenci1'in velisi) |

### Yönetici Girişi

| Kullanıcı Adı | Şifre |
|---|---|
| `admin` | `admin123` |

---

## ✨ Özellikler

### Öğrenci
- Notlarını ders ders görebiliyor (Sınav, Ödev, Proje, Sözlü ayrı ayrı)
- Karne ekranında harf notu çıkıyor (AA'dan FF'ye kadar)
- Her ders için hedef not belirleyebiliyor
- Devamsızlık takibi — 15 günlük limit var, aşınca uyarı veriyor
- Haftalık ders programını görebiliyor

### Öğretmen
- Öğrencilere not girebiliyor, notu silebiliyor
- Devamsızlık ekleyip çıkarabiliyor
- Sınıf genelinde rapor görebiliyor (kaç kişi geçiyor, kaç kişi kalıyor)

### Veli
- Admin tarafından eşleştirildiği öğrencilerin durumunu görüyor
- Notlar ve devamsızlık bilgisine erişiyor

### Admin
- Kullanıcı ekleyip silebiliyor
- Tüm notları ve devamsızlıkları görebiliyor
- Veli-öğrenci eşleştirmesi yapabiliyor
- Sistemi tamamen sıfırlayabiliyor

### Duyurular
- Admin ve öğretmenler duyuru yayınlayabiliyor (Normal / Acil / Bilgi)
- Herkes görebiliyor

---

## 🗄 Veri Saklama

Tüm veriler `localStorage`'da tutuluyor. Şu anahtarları kullanıyor:

| Anahtar | Ne Saklıyor |
|---|---|
| `SSS_USERS` | Kullanıcı listesi |
| `SSS_DATA` | Notlar, devamsızlıklar, dersler, duyurular, ders programı |
| `SSS_SESSION` | Aktif oturum |
| `SSS_THEME` | Tema tercihi (dark/light) |

Veri yapısı kabaca şöyle:

```json
{
  "grades": {
    "ogrenci1": {
      "Matematik": [
        { "type": "Sınav", "val": 85, "date": "2025-03-01" }
      ]
    }
  },
  "attendance": { "ogrenci1": 2 },
  "parentMap": { "veli1": ["ogrenci1"] }
}
```

---

## 🤖 AI Asistan

Projede bir de AI asistan var ama dışarıdan API kullanmıyor. Tamamen kural tabanlı, Türkçe anahtar kelimelerle çalışıyor. Örneğin "ortalamam kaç" yazınca kendi not verisinden hesaplayıp cevap veriyor.

Her rol için farklı sorular sorulabiliyor:

- **Öğrenci:** "Ortalamam kaç?", "En düşük notum hangi ders?", "Çalışma programı hazırla"
- **Öğretmen:** "Riskli öğrencileri listele", "Devamsızlık raporu ver"
- **Veli:** "Çocuğumun durumu nasıl?", "Devamsızlık riski var mı?"
- **Admin:** "Sistem özeti ver", "Kullanıcı istatistikleri"

Gerçek AI değil tabii, basit regex eşleştirmesi yapıyor ama sistemi tamamlayan güzel bir eklenti oldu.

---

## 📝 Ekstra Notlar

- Hem dark hem light mod destekleniyor, sağ üstteki 🌙 butonuyla geçiş yapılıyor
- Şifreler localStorage'da düz metin olarak tutuluyor — bu gerçek bir projede kesinlikle yapılmamalı ama bu bir okul projesi olduğu için önemli görmedim
- Veriler sadece o tarayıcıda kalıyor, başka cihazdan erişim yok
- Birden fazla kullanıcı aynı anda farklı sekmelerde giriş yapabilir ama oturum bilgisi paylaşıldığı için çakışma yaşanabilir

Projeyi geliştirirken en çok uğraştığım kısımlar admin paneli ve AI asistan oldu. Özellikle veli-öğrenci eşleştirme mantığını kurmak biraz zaman aldı.

---

*Smart School System v6 — HTML/CSS/JS okul projesi*
