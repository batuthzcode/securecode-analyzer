# SecureCode Analyzer demo ve sunum akışı

## Hazırlık

Komutları proje klasöründen çalıştır. İlk kurulum için Python 3.11 veya üstü gerekir. [Kurulum adımlarını](../README.md#kurulum) izleyip geliştirme bağımlılıklarını kur. Kurulum tamamlandıktan sonra aşağıdaki analizler internet bağlantısı gerektirmez. PowerShell örneklerinde her analizden sonra `$LASTEXITCODE` ile çıkış kodunu görebilirsin.

## 1. Kaynak kodu statik olarak incele

```powershell
securecode-analyzer src --format text
$LASTEXITCODE
securecode-analyzer sample_app --format text
$LASTEXITCODE
```

`src` taramasının çıkış kodu `0` olmalı. Demo klasöründe beş beklenen bulgu ve çıkış kodu `1` görünür. Bir bulguda kural kimliğini, önem seviyesini ve satır numarasını göster. Aynı taramayı `--format json` ile tekrarlayarak terminal ve JSON çıktısını karşılaştırabilirsin.

## 2. Bağımlılık ve önem eşiğini göster

```powershell
New-Item -ItemType Directory -Force reports/ci | Out-Null
python -m tools.run_ci_dependency_scan --fail-on critical
$LASTEXITCODE
python -m tools.run_ci_dependency_scan --fail-on high
$LASTEXITCODE
```

İki komut da aynı çevrimdışı OSV verisini kullanır ve `reports/ci/dependency-scan.json` konumuna rapor yazar. Beklenen bulgu `HIGH` düzeyindedir. Eşik `critical` iken çıkış kodu `0`, `high` iken `1` olur. Rapor, iki durumda da bulguyu gösterir. Demo bağımlılık dosyasını kurmadan yalnızca tarama girdisi olarak kullan.

## 3. Flask arayüzünü göster

```powershell
python -m flask --app sample_app run
```

`http://127.0.0.1:5000` adresinde örnek bir görev ekle, düzenle ve sil. Bu tur, analiz edilen örnek uygulamanın temel işlevini gösterir. Sunucuyu kapatmak için terminalde Ctrl+C kullan.

## 4. Raporları ve CI sonucunu göster

```powershell
python -m tools.generate_sample_app_reports --check
python -m tools.generate_self_analysis_report --check
python -m coverage run -m pytest -q
python -m coverage report
```

İnternet varsa [GitHub Actions geçmişinde](https://github.com/batuthzcode/securecode-analyzer/actions/workflows/ci.yml) seçtiğin çalışmanın commit’ini kontrol et. Test, statik analiz ve bağımlılık taraması işlerini aç. İnternet yoksa yerel test sonuçlarını ve şu kayıtlı raporları kullan.

- [Demo statik analiz raporu](../reports/sample-app/static-analysis.json)
- [Demo bağımlılık tarama raporu](../reports/sample-app/dependency-scan.json)
- [Projenin tamamı için statik analiz raporu](../reports/project/static-analysis.json)

## Beş dakikalık anlatım

1. **Problem ve kapsam, 45 saniye.** Python kaynak dosyalarında temel güvenlik ve kod kalitesi sorunlarını, sabit sürüm bağımlılıklarında bilinen güvenlik açıklarını arıyoruz.
2. **Mimari, 45 saniye.** Kod yapısında AST, yorumlarda token ve metin eşleştirmesi kullanıyoruz. Bağımlılık taraması paket adı ve sürümünü OSV verisiyle eşleştiriyor.
3. **İki tarama, 2 dakika.** Bir kaynak bulgusunun satırını aç. Çevrimdışı bağımlılık raporunda aynı bulgunun iki farklı önem eşiğinde çıkış kodunu nasıl değiştirdiğini göster.
4. **Flask ve CI, 1 dakika.** Bir görevi düzenle. Test sonucunu, CI işlerini ve kaydedilen JSON raporlarını göster.
5. **Öğrenilenler ve sınırlar, 30 saniye.** Kuralların ürettiği bulgular insan incelemesinden geçer. Kaydedilmiş OSV verisi tekrarlanabilir bir demo sağlar. Sürüm aralığı ve kilit dosyası desteği sonraki geliştirme alanlarıdır.
