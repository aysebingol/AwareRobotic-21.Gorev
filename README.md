# YOLOv5 İnsan Tespit Modeli Performans Analizi (Görev 21)

Bu döküman, eğitilen modelin başarı metriklerini ve eğitim sürecini analiz eder.

   Temel Metrikler
  mAP@0.5:** 0.117 (%11.7 Başarı)
  En İyi F1 Skoru: 0.09
  Eğitim Süresi: 50 Epoch
  
 Teknik Yorumlar

1. Öğrenme Eğrisi: 'val/box_loss' grafiğindeki düzenli düşüş, modelin nesne koordinatlarını belirleme konusunda (bounding box) doğru yolda olduğunu göstermektedir.
2. Hata Analizi: F1 skorunun ve mAP değerinin düşük kalması, modelin henüz yeterince varyasyon görmediğini veya eğitimin erken kesildiğini (early stopping/low epoch) işaret etmektedir.
3. Modelin Güçlü Yanı: Model, düşük güven eşiklerinde (Confidence: 0.048) nesneleri yakalamaya başlamıştır. Bu, temel bir görsel anlayışın geliştiğini kanıtlar.
