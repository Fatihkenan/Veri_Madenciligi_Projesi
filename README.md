# Pima Indians Diabetes - Erken Aşama Diyabet Tahmini

Bu proje, BLM308 Veri Madenciliği dersi final projesi kapsamında geliştirilmiştir. CRISP-DM süreçleri takip edilerek Pima Indians Diabetes veri seti üzerinde uçtan uca bir makine öğrenmesi boru hattı (pipeline) kurulmuştur.

## Dosya Yapısı
- kod/: Veri işleme, modelleme ve XAI (SHAP) aşamalarını içeren `diyabet_tahmini.ipynb` dosyası bu dizindedir.
- veri/: Çalışmada kullanılan orijinal veri seti (`pima_diabetes.csv`) bu dizindedir.
- rapor.pdf: Projenin detaylı analizini, literatür taramasını ve iş değeri yorumlarını içeren final raporu.

## Nasıl Çalıştırılır?
1. Bilgisayarınızda Python 3.x yüklü olduğundan emin olun.
2. Gerekli kütüphaneleri kurmak için terminalde şu komutu çalıştırın:
   pip install pandas scikit-learn jupyter shap matplotlib seaborn
3. `kod/diyabet_tahmini.ipynb` dosyasını Jupyter Notebook veya VS Code üzerinden açıp hücreleri sırasıyla çalıştırabilirsiniz.

## Eklenen Bonus Özellikler
- GitHub Reposu Entegrasyonu
- Hata Analizi (Confusion Matrix)
- SHAP ile Model Yorumlanabilirliği (XAI)
