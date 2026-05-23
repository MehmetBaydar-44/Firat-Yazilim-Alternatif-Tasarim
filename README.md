\# Fırat Üniversitesi Yazılım Mühendisliği Bölümü - Alternatif Web Sitesi Tasarımı



Bu proje, Fırat Üniversitesi Teknoloji/Mühendislik Fakültesi Yazılım Mühendisliği Bölümü'nün mevcut web sitesinin daha modern, kullanıcı dostu (UI/UX) ve modüler bir mimariyle yeniden tasarlanması amacıyla geliştirilmiş \*\*alternatif bir frontend (arayüz) konsept çalışmasıdır.\*\*



Proje, güncel web geliştirme standartlarına uygun olarak saf HTML5, CSS3 ve yerleşik JavaScript (Fetch API) teknolojileriyle, herhangi bir ağır kütüphane veya framework (React, Vue vb.) bağımlılığı olmadan geliştirilmiştir.



\---



\## Öne Çıkan Özellikler



\### 1. Modüler ve Bileşen Tabanlı (Component-Based) Mimari

Geleneksel çok sayfalı statik sitelerin aksine, bu projede \*\*DRY (Don't Repeat Yourself)\*\* prensibi uygulanmıştır. 

\* Sayfaların üst bar, logo ve menü alanlarını içeren \*\*Header\*\* (`header.html`) kısmı ile kurumsal bilgilerin yer aldığı \*\*Footer\*\* (`footer.html`) kısmı ayrı birer bağımsız bileşen olarak kodlanmıştır.

\* Ana sayfalar (`index.html`, `hakkimizda.html`, `akademik-personel.html`, `idari-personel.html`, `genel-bilgi.html`, `ders-listesi.html`), bu ortak bileşenleri JavaScript \*\*Fetch API\*\* kullanarak asenkron bir şekilde dinamik olarak içeriye aktarır. Bu sayede menüde yapılacak tek bir değişiklik tüm sitede anında güncellenir.



\### 2. Gelişmiş CSS Grid ve Flexbox Mimarisi

\* Duyurular ve haberler panosu (`duyuru.css`), akademik ve idari personel listeleri (`akademik.css`) tamamen \*\*CSS Grid\*\* kullanılarak `repeat(auto-fit, minmax(...))` düzeninde responsive (mobil uyumlu) tasarlanmıştır. Ekran boyutu küçüldüğünde elemanlar kırılmadan veya taşmadan otomatik olarak alt alta hizalanır.

\* Menü ve üst bar elemanları ise esnek hizalama için \*\*CSS Flexbox\*\* mimarisiyle inşa edilmiştir.



\### 3. Gizlilik (KVKK) ve Performans Odaklı Profil Yapısı

\* Personel sayfalarında hoca fotoğraflarının harici ortamlarda (GitHub vb.) izinsiz barındırılmasının önüne geçmek ve KVKK uyumluluğunu sağlamak amacıyla \*\*Letter Avatars (Baş Harf Profil Kartları)\*\* yapısı kurulmuştur.

\* Fotoğraf yüklenmediği durumlarda (veya kalıcı tasarım tercihi olarak) hocaların isim baş harfleri (`BA`, `FÖ` vb.) kurumsal bordo rengiyle şık bir çember içinde otomatik olarak ortalanır. Bu yaklaşım hem gereksiz HTTP görsel isteklerini engelleyerek sayfa hızını (PageSpeed) artırır hem de minimalist bir tasarım sunar.



\### 4. Saf CSS ile İnteraktif Çözümler (No-JS Toggles)

\* Arama kutusu ve Hızlı Erişim menüsü gibi açılır paneller, şişirilmiş JavaScript kütüphaneleri yerine saf CSS seçicileri (`:checked` checkbox hilesi) kullanılarak tasarlanmıştır. Bu sayede tarayıcı yorumlama yükü sıfıra indirilmiştir.



\---



\## Kullanılan Teknolojiler



\* \*\*HTML5:\*\* Semantik etiketleme ve yapısal kurgu.

\* \*\*CSS3:\*\* Özel renk paletleri (`#922237` kurumsal bordo, tonlamalı koyu gri ve soft arkaplanlar), CSS Grid, Flexbox, Geçiş Efektleri (`transition`, `transform: translateY`).

\* \*\*JavaScript (ES6+):\*\* Asenkron bileşen yükleme (`Fetch API`, `Promises`).



\---



\## Klasör Yapısı



```bash

├── index.html                  # Ana Sayfa (Duyuru, Birim ve Üniversite Haberleri)

├── hakkimizda.html             # Bölüm Hakkında, Misyon ve Vizyon Sayfası

├── akademik-personel.html      # Akademik Kadro Profil Kartları Sayfası

├── idari-personel.html         # İdari Kadro Profil Kartları Sayfası

├── genel-bilgi.html            # Lisans Eğitimi Genel Bilgilendirme Sayfası

├── ders-listesi.html           # Müfredat ve Ders Planı PDF Tablo Sayfası

├── İletisim.html               # Adres, İletişim Bilgileri ve Bize Ulaşın Formu

│

├── header.html                 # Dinamik Yüklenen Üst Bar, Logo, Arama ve Navigasyon Bileşeni

├── footer.html                 # Dinamik Yüklenen Kurumsal Alt Bilgi ve Sorumluluk Bileşeni

│

├── design.css                  # Genel Tema, Top-bar, Navbar ve Footer Stilleri

├── duyuru.css                  # Ana Sayfa Grid Haber/Duyuru Panosu Stilleri

├── hakkimizda.css              # İçerik Sayfaları, Listeler ve Doküman Tabloları Stilleri

├── akademik.css                # Personel Sayfaları Profil Kartları ve Hover Efektleri Stilleri

│

├── firat-logo-yeni.png         # Kurumsal Fırat Üniversitesi Logosu

└── search\_24dp\_E3E3E3\_...png   # Arama Menüsü Büyüteç İkonu



\## Kurulum ve Çalıştırma

Projede JavaScript fetch() fonksiyonları kullanıldığı için, güvenlik politikaları (CORS) gereği HTML dosyalarına doğrudan çift tıklayarak (file:/// protokolü ile) açtığınızda dinamik alanlar (Header/Footer) yüklenmeyebilir.



Projeyi sorunsuz bir şekilde görüntülemek için yerel bir sunucu (Local Server) kullanılması gerekmektedir:



Bu depoyu bilgisayarınıza indirin veya klonlayın.



VS Code editörünü kullanıyorsanız, projeyi açtıktan sonra sağ alt köşedeki "Go Live" (Live Server) butonuna tıklayarak yerel sunucuda (http://127.0.0.1:5500) başlatın.



Veya projenizi XAMPP, WAMP gibi yerel sunucuların htdocs / www klasörüne atarak tarayıcınızdan localhost/ üzerinden çalıştırın.



Proje Geliştiricisi

Mehmet Baydar - Yazılım Mühendisi Adayı / Fırat Üniversitesi



Rol: UI/UX Tasarım, Frontend Mimari ve Kodlama



Not: Bu proje tamamen eğitim ve portfolyo amaçlı tasarlanmış bağımsız bir konsept çalışmasıdır. Resmi Fırat Üniversitesi web sitesi değildir.



\### Proje Ekran Görüntüleri



!\[Ana Sayfa Panosu](ekranGoruntuleri/anaSayfa.png)

!\[Akademik Personel Sayfası](ekranGoruntuleri/akademikPersonel.png)

!\[Lisans Genel Bilgi](ekranGoruntuleri/lisansbilgi.png)

