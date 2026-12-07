# SecureCode Analyzer mimarisi

## Uygulanan bileşenler

| Bileşen | Girdi ve işlem | Çıktı |
| --- | --- | --- |
| Statik kod analizi | Bir klasördeki Python dosyaları bulunur ve kaynak olarak okunur. Analiz motoru AST ve metin kurallarını uygular. | Kural adı, kimliği, önem seviyesi ve kaynak konumu içeren sıralı metin veya JSON raporu |
| Bağımlılık taraması | `requirements.txt` içindeki sabit sürümler okunur. Paket adı normalize edilir ve PyPI paket adı ile sürümü OSV kaynağına sorgulanır. | Advisory, önem seviyesi ve mevcutsa düzeltilmiş sürüm içeren metin veya JSON raporu |
| Flask demo uygulaması | Görevler HTML arayüzü veya JSON API üzerinden oluşturulur, listelenir, güncellenir ve silinir. Depo bellekte tutulur. | Tarayıcı arayüzü ve API yanıtları |
| CI | Python 3.11 testleri ve kapsam kontrolü çalışır. Sonraki işlerde kaynak kod ve çevrimdışı bağımlılık raporları doğrulanır. | İş durumları ve 14 gün saklanan JSON raporları |

## Mimari kararlar

- **Kaynak kod yürütülmeden incelenir.** Fonksiyon, sınıf ve `except` gibi dil yapılarında AST kullanılır. TODO ve FIXME gibi yorumlar için Python token’ları incelenir. AST yorumları taşımadığı için iki yöntem farklı kural türlerini tamamlar.
- **Kurallar, tarama ve çıktı biçimi ayrıdır.** Dosya keşfi ve okuması analiz motorundan ayrıdır. Her kural bir bulgu üretir. Aynı bulgular terminal veya JSON biçimine dönüştürülebilir. Sabit parola uyarısı değeri rapora yazmaz.
- **Bağımlılık kaynağı değiştirilebilir.** Normal kullanımda OSV sorgulanır. Test ve CI, aynı tarama akışını kaydedilmiş OSV yanıtıyla çalıştırır. Bu sayede ağ kesintileri ve OSV verisinin değişmesi doğrulama sonucunu etkilemez.
- **Rapor ve başarısızlık eşiği bağımsızdır.** Rapor tüm bulguları gösterir. `--fail-on` yalnızca çıkış kodunu belirler. `0` eşik aşılmadığında, `1` eşiği karşılayan bulgu olduğunda ve `2` işlem hatasında kullanılır.
- **Demo girdileri uygulama çalışma zamanından ayrıdır.** Statik analiz örneği Flask tarafından içe aktarılmaz. Bağımlılık örneği tarayıcı girdisidir. Flask uygulaması kendi çalışma bağımlılıklarını ayrı bir dosyada tutar.

## Sürüm kapsamı ve doğrulama

Altı statik kural, sabit Python bağımlılık sürümlerinin taraması, iki çıktı biçimi ve her iki CLI için önem eşiği tamamlandı. Statik kurallar sonucu insan incelemesi gerektiren bulgular olarak sunar. Bağımlılık tarayıcısı kesin sürümleri işler. Sürüm aralıkları, kilit dosyaları, veri akışı analizi ve otomatik düzeltme bu sürümün kapsamı dışındadır.

- [Çalıştırma ve beklenen çıktılar](demo.md)
- [Analiz kapsamı](scope.md)
- [CI ve rapor saklama](ci.md)
- [Tüm proje üzerinde ölçülen sonuçlar](self-analysis.md)
