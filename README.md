\# LM Studio \& LLM Tabanlı Sentetik Veri Eğitim Projesi



Bu proje, yerel bir Dil Modeli (LLM) kullanarak sentetik bir veri seti oluşturmayı, bu verileri embedding modelleriyle vektörleştirmeyi ve temel optimizasyon algoritmalarıyla eğitmeyi amaçlayan uçtan uca bir makine öğrenmesi akışıdır.



\## 🚀 Özellikler

\- \*\*Veri Üretimi:\*\* LM Studio (OpenAI API uyumlu) üzerinden yerel LLM entegrasyonu.

\- \*\*NLP İşleme:\*\* Regex tabanlı metin temizleme ve veri normalizasyonu.

\- \*\*Embedding:\*\* `turkish-e5-large` modeli ile yüksek kaliteli Türkçe vektör üretimi.

\- \*\*Optimizasyon:\*\* GD, SGD ve Adam algoritmalarının manuel implementasyonu ve karşılaştırılması.



\## 🛠 Kurulum

1\. LM Studio'yu indirin ve bir model yükleyip 'Local Server'ı başlatın.

2\. Gerekli kütüphaneleri yükleyin:

&#x20;  ```bash

&#x20;  pip install pandas numpy torch sentence-transformers openai requests matplotlib

