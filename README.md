# Yapay Sinir Ağları (YSA) Ara Sınav Projesi — Bank Marketing MLP Benchmarking

Bu depo, **Yapay Sinir Ağları** dersi kapsamında hazırlanan ara sınav projesini (`ysa-midterm-bank-marketing`) ve bankacılık pazarlama veri seti üzerinde yürütülen PyTorch tabanlı Çok Katmanlı Algılayıcı (MLP) deneylerini içermektedir.

## Proje Özeti
Projede 12 deneylik yapılandırma (`config.json`) üzerinden modelleme ve karşılaştırma adımları yürütülmüş, iç içe çapraz doğrulama ve nihai test süreçleri uygulanmış, elde edilen görseller, sonuçlar ve teknik rapor tek bir akışta bir araya getirilmiştir.

## Proje Akış Diyagramı
![MLP Modelleme ve Değerlendirme Akış Diyagramı](tumsurec_akis_16x9.png)

## Depo Yapısı
* `eda.ipynb`: Keşifsel veri analizi (EDA) ve EDA sonrası üretilen görsellerin hazırlanması
* `nestedcv.ipynb`: İç içe çapraz doğrulama (Nested CV) ve ilgili çıktıların üretilmesi
* `finaltest.ipynb`: Nihai test değerlendirmesi ve sonuç dosyalarının oluşturulması
* `config.json`: 12 deneylik konfigürasyon dosyası
* `tumsurec_akis_16x9.png`: Tüm modelleme ve değerlendirme sürecinin yatay akış diyagramı
* `Yapay_Sinir_Aglari_MLP_Teknik_Rapor.pdf`: Projenin teknik raporu
* `figures/`: EDA, Nested CV ve nihai test sonrası oluşan grafik ve görseller
* `results/`: Deney ve çalıştırma sonuç dosyaları
* `README.md`: Proje dokümantasyonu

## Çalıştırma Sırası
Gerekli Python paketleri (`torch`, `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`) kurulu bir ortamda defterler şu sırayla çalıştırılabilir:

1. `config.json` içindeki 12 deney parametresini kontrol edin.
2. `eda.ipynb` defterini çalıştırarak veri incelemesini ve ilk görselleri oluşturun.
3. `nestedcv.ipynb` defterini çalıştırarak çapraz doğrulama sonuçlarını üretin.
4. `finaltest.ipynb` defterini çalıştırarak nihai test sonuçlarını ve görselleri `results/` ile `figures/` klasörlerine kaydedin.

## Rapor ve Çıktılar
* **Teknik Rapor:** `Yapay_Sinir_Aglari_MLP_Teknik_Rapor.pdf`
* **Görseller:** `figures/`
* **Sonuçlar:** `results/`

## Notlar
* Ham veri dosyaları depo kuralları gereği bu depoya dahil edilmemiştir.
