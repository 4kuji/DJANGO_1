# 🧑‍🤝‍🧑 Django Members Projesi

Bu proje, Django ile geliştirilmiş basit bir “üyeler listesi” (members) uygulamasıdır.  
Ana sayfadan üyelere ulaşılır, her üyeye tıklanınca detay sayfasında bilgileri görüntülenir.


---

## 🖼️ Özellikler

- Ana sayfadan members (üyeler) listesine erişim  
- Her üyeye özel detay sayfası  
- Django model, view, template kullanımı   
- `.env` ile gizli bilgilerin korunması

---

## 🚀 Kurulum

```bash
# 1. Projeyi klonla
git clone https://github.com/kullaniciadi/django-members.git
cd django-members

# 2. Sanal ortam oluştur
python -m venv venv
source venv/bin/activate  # Windows için: venv\Scripts\activate

# 3. Gereksinimleri yükle
pip install -r requirements.txt

# 4. Migrasyonları çalıştır
python manage.py migrate

# 5. Sunucuyu başlat
python manage.py runserver
```

---

## 🗂️ Yapı

```
.
├── members/           # Uygulama klasörü
│   ├── models.py      # Üye modeli
│   ├── views.py       # Liste ve detay sayfası view'ları
│   ├── urls.py        # URL yönlendirmeleri
│   └── templates/     # HTML dosyaları
│       └── members/
│   └── static/        #CSS dosyaları   
│
├── myproject/         # Ana proje klasörü
│   └── settings.py
│
├── .env               # Gizli bilgiler (SECRET_KEY vs.)
├── requirements.txt
└── manage.py
```

---

## 🔐 Ortam Değişkenleri

`.env` dosyası içinde en az şu değerler olmalıdır:

```
SECRET_KEY=senin-secret-keyin
DEBUG=True
```

> `.env` dosyası `.gitignore` içinde olduğu için repoya dahil edilmez.

---

## 💬 Not

Bu proje Django öğrenme sürecimin bir parçası olarak geliştirildi.  
