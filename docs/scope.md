# İş Tanımı ve Kapsam Dokümanı

## 1. Projenin Amacı

Bu projenin amacı, Python projelerinde temel kod kalitesi problemlerini tespit eden bir statik kod analiz aracı ve kullanılan bağımlılıklardaki bilinen güvenlik açıklarını tespit eden bir bağımlılık güvenlik tarama aracı geliştirmektir.

Araçlar komut satırından çalışır, terminal veya JSON biçiminde rapor üretir ve GitHub Actions üzerinden doğrulanır.

## 2. Çözülecek Problem

Yazılım projelerinde kod kalitesi problemleri ve güvenlik açığı bulunan bağımlılıklar manuel incelemelerde gözden kaçabilir.

Bu proje aşağıdaki problemlere temel seviyede çözüm üretmeyi hedeflemektedir:

- Çok uzun fonksiyonların tespit edilmesi
- Boş `except` bloklarının bulunması
- TODO ve FIXME ifadelerinin raporlanması
- İsimlendirme kurallarına uymayan sınıf ve fonksiyonların belirlenmesi
- Kod içerisine sabit olarak yazılmış olabilecek parola ve erişim anahtarlarının tespit edilmesi
- Güvenlik açığı bulunan Python bağımlılıklarının belirlenmesi
- Kontrollerin CI/CD sürecinde otomatik olarak çalıştırılması

## 3. Proje Kapsamı

İlk sürümde tamamlanan bileşenler şunlardır.

- Python kaynaklarını çalıştırmadan inceleyen altı statik analiz kuralı
- `requirements.txt` içindeki `paket==sürüm` girdilerini OSV ile karşılaştıran bağımlılık tarayıcısı
- Terminal ve JSON raporları ile her iki araç için önem seviyesine göre çıkış kodu
- Bellekte görev saklayan ve HTML ile JSON işlemleri sunan Flask demo uygulaması
- Birim ve entegrasyon testleri, test kapsamı denetimi ve GitHub Actions iş akışı
- Kurulum, kullanım, mimari ve çevrimdışı demo dokümantasyonu

## 4. Kapsam Dışı Konular

Aşağıdaki konular ilk sürümün kapsamı dışında tutulacaktır:

- Python dışındaki programlama dillerinin analizi
- SonarQube seviyesinde gelişmiş statik analiz
- Trivy seviyesinde kapsamlı bağımlılık ve container taraması
- Veri akışı ve kontrol akışı analizi
- Üretim ortamına hazır büyük bir web uygulaması
- Gerçek zamanlı güvenlik takip paneli
- Kullanıcı hesabı ve yetkilendirme sistemi
- Otomatik kod düzeltme
- Tüm Python bağımlılık formatlarının desteklenmesi

## 5. Hedef Kullanıcılar

Projenin hedef kullanıcıları şunlardır:

- Python geliştiricileri
- Yazılım geliştirme ekipleri
- DevOps ekipleri
- Temel güvenlik kontrolleri yapmak isteyen öğrenciler
- CI/CD süreçlerine kalite ve güvenlik kontrolü eklemek isteyen ekipler

## 6. Kullanım Senaryoları

### Statik kod analizi

Kullanıcı analiz edilecek Python proje klasörünü komut satırından araca verir. Araç Python dosyalarını tarar, aktif kuralları çalıştırır ve tespit edilen problemleri raporlar.

### Bağımlılık taraması

Kullanıcı bir `requirements.txt` dosyasını araca verir. Araç bağımlılık isimlerini ve sürümlerini okur, güvenlik açığı verileriyle karşılaştırır ve bulunan açıkları raporlar.

### CI/CD kullanımı

GitHub Actions, pull request ve `main` dalına yapılan push işlemlerinde çalışır. Bulgular seçilen önem eşiğini karşılıyorsa ilgili komut başarısızlık kodu üretir. CI’daki bağımlılık taraması, aynı sonucu yeniden üretebilmek için kaydedilmiş OSV yanıtını kullanır.

## 7. Başarı Kriterleri

Proje aşağıdaki koşullar sağlandığında başarılı kabul edilecektir:

- Statik analiz aracı Python dosyalarını tarayabilmelidir.
- En az üç statik analiz kuralı doğru şekilde çalışmalıdır.
- Bulgularda dosya adı ve satır numarası bulunmalıdır.
- Terminal ve JSON çıktısı üretilebilmelidir.
- `requirements.txt` dosyasındaki bağımlılıklar okunabilmelidir.
- En az bir gerçek güvenlik açığı doğru şekilde tespit edilebilmelidir.
- CVE ve advisory verileri gerçek güvenilir kaynaklardan alınmalıdır.
- Araçlar analiz sonucuna göre exit code üretmelidir.
- Temel bileşenler unit testlerle doğrulanmalıdır.
- Araçlar GitHub Actions içerisinde çalıştırılabilmelidir.
- Kurulum ve kullanım adımları README dosyasında açıklanmalıdır.

## Navigation

- [Proje dokümantasyonuna dön](README.md)
- [Uygulanan mimariyi incele](architecture.md)
- [Çevrimdışı demoyu çalıştır](demo.md)
- [Tüm bileşenlere git](components/README.md)
- [Projenin ana sayfasına dön](../README.md)
