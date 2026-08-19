# GPR Object Detection & Analysis Engine (Yere Nüfuz Eden Radar Hiperbol Tespit Motoru)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch)](https://pytorch.org)
[![RT-DETR](https://img.shields.io/badge/Model-RT--DETR-brightgreen?style=for-the-badge)](https://github.com/lylyli/RT-DETR)
[![YOLOv11](https://img.shields.io/badge/Model-YOLOv11-orange?style=for-the-badge)](https://github.com/ultralytics/ultralytics)
[![Faster R-CNN](https://img.shields.io/badge/Model-Faster%20R--CNN-red?style=for-the-badge)](https://torchvision.readthedocs.io)
[![Flask](https://img.shields.io/badge/Web-Flask%20UI-black?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com)
[![License](https://img.shields.io/badge/License-Academic%20%2F%20Proprietary-purple?style=for-the-badge)](#-proje-künyesi--akademik-telif)

---

## 📌 Proje Hakkında (Project Overview)

Bu proje, **GPR (Ground Penetrating Radar / Yere Nüfuz Eden Radar)** yeraltı görüntüleme verilerinden (B-scan) boru, kablo, yeraltı boşlukları ve gömülü nesneler tarafından oluşturulan **hiperbolik sinyal yansımalarını** yapay zeka modelleriyle otomatik olarak tespit eden web tabanlı bir **Veri Analiz Motorudur**.

GPR taramalarında yeraltı toprak yapısı, nem ve gürültü nedeniyle sinyaller oldukça karmaşık ve silik hale gelebilmektedir. Proje kapsamında güncel Derin Öğrenme (Deep Learning) modelleri eğitilmiş, karşılaştırılmış ve kullanıcı dostu bir karar destek arayüzü ile entegre edilmiştir.

---

## 🚀 Öne Çıkan Özellikler (Key Features)

- **Çoklu Model Desteği (Multi-Model Architecture):**
  - **RT-DETR (Real-Time Detection Transformer):** Global Attention mekanizması sayesinde toprak gürültüsü ve karmaşık bağlam içeren verilerde en yüksek doğruluğu sunan ana model.
  - **YOLOv11 (Single-Stage CNN):** Anlık (Real-time) analizler için optimize edilmiş hızlı ve hassas tek aşamalı nesne tespit modeli.
  - **Faster R-CNN (Two-Stage Baseline):** Karşılaştırmalı performans analizi için entegre edilmiş ikili aşamalı geleneksel tespit modeli.
- **Dinamik Güven Eşiği (Confidence Thresholding):**
  - **Düşük Eşik (0.15 - 0.25):** Derinde kalmış, silik ve zayıf hiperbol sinyallerini yakalar (gözden kaçma riskini en aza indirir).
  - **Yüksek Eşik (0.50 ve üstü):** Sadece net ve yüksek belirginlikteki parabolleri göstererek toprak gürültüsünden kaynaklı yanlış alarmları (False Positive) önler.
- **Görsel Web Arayüzü (Web Interface):**
  - GPR B-scan görsellerini yükleme.
  - Tespit edilen hiperbol sınırlayıcı kutularının (*bounding box*) ve hedef sayısının anlık görselleştirilmesi.

---

## 🖼️ Web Arayüzü & Uygulama Ekran Görüntüleri (UI Showcase)

### 1. RT-DETR Model Analizi (Transformer - En Yüksek Doğruluk)
![RT-DETR Analysis](assets/app_rtdetr.png)

### 2. YOLOv11 Model Analizi (Tek Aşamalı - Hızlı & Hassas)
![YOLOv11 Analysis](assets/app_yolov11.png)

### 3. Faster R-CNN Model Analizi (İki Aşamalı - Baseline Karşılaştırma)
![Faster R-CNN Analysis](assets/app_faster_rcnn.png)

---

## 📊 Model Performans Karşılaştırması (Benchmark Comparison)

| Yapay Zeka Modeli | Mimari Yapısı | Başarım Odak Noktası | Toprak Gürültüsü Direnci | Önerilen Kullanım Senaryosu |
| :--- | :--- | :--- | :--- | :--- |
| **RT-DETR** | Transformer + Global Attention | **En Yüksek Doğruluk** (Ana Model) | 🟢 Çok Yüksek | Karmaşık yeraltı yapıları & derin sinyaller |
| **YOLOv11** | One-Stage CNN | **Hız & Hassasiyet** (Önerilen) | 🟡 Yüksek | Gerçek zamanlı saha taramaları |
| **Faster R-CNN** | Two-Stage RPN | Baseline / Sınır Modeli | 🔴 Orta | Karşılaştırmalı benchmark ve kontrol |

---

## 🧠 Sistem Mimarisi & Çalışma Akışı (System Workflow)

```
GPR B-scan Görüntüsü Yükleme
       ↓
Görüntü Ön İşleme & Ölçeklendirme
       ↓
Model Seçimi (RT-DETR / YOLOv11 / Faster R-CNN)
       ↓
Güven Eşiği (Confidence Thresholding) Filtreleme
       ↓
Bounding Box & Hedef Sayısı Görselleştirme
       ↓
Web Arayüzünde Sonuç Gösterimi
```

---

## 📑 Proje Künyesi & Akademik Telif (Credits & Disclaimer)

> **⚠️ BİLGİLENDİRME / ACADEMIC DISCLAIMER:**
> Bu depo, **Bilgisayar Mühendisliği Lisans Bitirme Projesi** kapsamında geliştirilen GPR Veri Analiz Motoru'nun **portfolyo ve tanıtım (showcase)** versiyonudur.
> Fikri mülkiyet koruması ve akademik değerlendirme süreçleri nedeniyle özgün **kaynak kodları (.py)**, **eğitilmiş ağırlık dosyaları (.pt)** ve **özel veri seti** kamuya kapalı tutulmaktadır.

- **Proje Adı:** GPR Nesne Tespiti ve Veri Analiz Motoru
- **Geliştiriciler:**
  - Şevval Üveyik (Öğrenci No: 22040301034)
  - Eslem Berra Özel (Öğrenci No: 22040301016)
- **Lisans:** Tüm hakları saklıdır (Academic & Proprietary).
