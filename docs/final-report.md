# Staj projesi kapanış raporu

## Ne yaptım?

Python kaynaklarını çalıştırmadan inceleyen statik analiz aracı ile sabit
bağımlılık sürümlerini OSV ile karşılaştıran tarayıcının kurulum ve kullanımını
belgeledim. Kural adını rapor çıktısında görünür hâle getirdim. Flask örneği,
kayıtlı raporlar ve çevrimdışı OSV verisi için demo akışını hazırladım.

## Ne öğrendim?

AST, fonksiyon ve `except` bloğu gibi dil yapılarına erişim sağlıyor. Yorumlar
ise Python token’ları üzerinden incelenebiliyor. OSV yanıtını sabitlemek, CI
kontrolünün tekrar üretilebilmesini sağlıyor. Önem eşiği komutun çıkış kodunu
değiştirirken rapor bulguyu göstermeye devam ediyor.

## Nerede takıldım?

Ana dal ile kullanım kılavuzu dalı README’yi ayrı ayrı değiştirmişti. Ana daldaki
hızlı başlangıç, proje yapısı ve lisans bilgilerini ayrıntılı kılavuzla
birleştirdim. Çevrimdışı demo için kaydedilmiş gerçek OSV yanıtını kullandım.

## Önümüzdeki hafta ne yapacağım?

Kapanış PR’ındaki inceleme geri bildirimlerini ele alacağım. Projeyi sunarken
bir statik bulgunun kaynak satırını, bağımlılık raporundaki düzeltme bilgisini
ve CI eşiğinin nasıl çalıştığını göstereceğim.

## Teslim bağlantıları

- [Kurulum ve CLI kullanımı](../README.md#kurulum)
- [Teknik mimari ve kararlar](architecture.md)
- [Demo ve sunum akışı](demo.md)
- [CI ve raporlar](ci.md)
