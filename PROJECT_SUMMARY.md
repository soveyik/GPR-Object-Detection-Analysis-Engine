# GPR Nesne Tespiti Proje Özeti & Teknik Detaylar

## 1. Proje Özeti (Abstract)
Yere Nüfuz Eden Radar (GPR - Ground Penetrating Radar), yeraltı katmanlarını tahribatsız bir şekilde incelemek için yüksek frekanslı elektromanyetik dalgalar kullanan bir jeofizik yöntemdir. GPR cihazı tarafından üretilen B-scan görsellerinde gömülü silindirik nesneler (boru, kablo, boşluk) karakteristiği gereği **hiperbol (parabol)** yansımaları oluşturur.

Bu projede, GPR B-scan görsellerindeki hiperbolik yansımaların tespiti için en güncel Derin Öğrenme nesne tespit algoritmaları (**RT-DETR**, **YOLOv11** ve **Faster R-CNN**) eğitilmiş ve karşılaştırılmıştır. Elde edilen modeller web tabanlı Flask arayüzüne entegre edilerek operatörlerin yeraltı analizlerini anlık ve hassas bir şekilde yapması sağlanmıştır.

## 2. GPR Hiperbol Oluşum Fiziği
GPR verisinde bir hiperbolün matematiksel modeli aşağıdaki denklem ile ifade edilir:

$$ (t / t_0)^2 - (4 x^2 / (v^2 * t_0^2)) = 1 $$

Burada:
- x: GPR alıcı-vericisinin dikey eksendeki konumu
- t: EM dalgasının toplam gidiş-dönüş süresi (Two-Way Travel Time)
- t0: Nesnenin tam üzerindeki en kısa süredeki yansıma zamanı
- v: Toprak ortamındaki elektromanyetik dalga hızı

## 3. Veri Ön İşleme ve Veri Artırma (Data Augmentation)
Model eğitiminde genelenebilirliği artırmak ve aşırı öğrenmeyi (overfitting) önlemek amacıyla şu yöntemler uygulanmıştır:
- **Döndürme (Rotation):** ±10° açı ile küçük eğim simülasyonları
- **Parlaklık Ayarı (Brightness):** Farklı nem ve toprak yoğunluğu koşullarını simüle etme
- **Yatay Eksen Aynalama (Horizontal Flip):** Sinyal simetrisi artırımı

## 4. Model Karşılaştırma Sonuçları
- **RT-DETR:** Sinyal gürültüsünün yoğun olduğu derin katmanlarda **Global Attention** mekanizması ile en yüksek mAP@50 başarısını elde etmiştir.
- **YOLOv11:** Tek aşamalı evrişimsel mimarisiyle düşük işlem süresi (milisaniyeler düzeyinde) ve yüksek doğruluk dengesi sağlamıştır.
- **Faster R-CNN:** Klasik ikili aşamalı baseline model olarak kullanılmış, RPN aşamasında gürültülü alanlarda daha fazla yanlış alarm ürettiği gözlemlenmiştir.
