Türkçe İsim Üreten Bigram Modeli

Türkçe isimlerle eğitilmiş bir karakter seviyesi (character-level) bigram dil modeli. Model, bir isim listesindeki harf geçişlerini öğrenir ve bu örüntülere benzeyen yeni Türkçe isimler üretir.

Bu proje, Andrej Karpathy'nin makemore serisi temel alınarak, İngilizce isimler yerine Türkçe isimlerle ve Türkçe alfabesine (ç, ğ, ı, ö, ş, ü) uyarlanarak hazırlanmıştır.

Ne Yapıyor?

Model, "bir harften sonra hangi harfin gelme olasılığı nedir?" sorusunu öğrenir. Örneğin Türkçe isimlerde m harfinden sonra sıklıkla e (mehmet, merve) geldiğini veriden çıkarır. Ardından bu olasılıkları kullanarak, isim başını belirten . karakterinden başlayıp, harf harf ilerleyerek yeni isimler türetir.

İki Yöntem

Aynı problem iki farklı yaklaşımla çözülmüştür:

1. Sayım (counting) yöntemi: Veri taranarak her harf çiftinin kaç kez geçtiği sayılır, bu sayımlar normalize edilerek olasılık tablosuna dönüştürülür.

2. Sinir ağı (neural network) yöntemi: Tek katmanlı bir ağ, gradyan inişi (gradient descent) ile eğitilir. Ağırlıklar rastgele başlar, geri yayılım (backpropagation) ile adım adım güncellenir ve loss değeri düşürülür.

İki yöntem de birbirine çok yakın sonuçlar üretir. Sinir ağı yaklaşımı, sayım yöntemine göre daha esnektir: daha karmaşık ve büyük modellere (MLP, Transformer) ölçeklenebilir.

Kullanılan Teknikler
One-hot encoding ile harflerin sayısal temsili
Matris çarpımı ile tek katmanlı ağ
Softmax ile olasılığa dönüştürme
Negative log likelihood (kayıp fonksiyonu)
Model smoothing / regularization
PyTorch ile otomatik türev (loss.backward())
Dosyalar
turkish_names.txt — Eğitim verisi (Türkçe isimler, her satırda bir isim)
Notebook — Verinin işlenmesi, modelin eğitimi ve isim üretimi
Çalıştırma

Notebook'u Google Colab veya Jupyter'da açıp hücreleri sırayla çalıştırmak yeterlidir. Gereksinimler:

torch
matplotlib
Örnek Çıktılar

Model, Türkçe'nin harf dokusuna benzeyen isimler üretir. Bazı çıktılar gerçek isimlere yakınken (gül, oz), bazıları Türkçe'ye benzeyen ama anlamsız birleşimlerdir. Bunun nedeni bigram modelinin yalnızca bir önceki harfe bakması, daha uzun bağlamı hatırlamamasıdır.

Notlar

Bu bir öğrenme projesidir. Bigram modeli, dil modellemenin en temel adımıdır; sınırlı bağlam nedeniyle ürettiği isimler her zaman anlamlı olmaz. Daha akıcı sonuçlar için model, birden fazla önceki harfe bakan bir MLP mimarisine veya daha ileri yapılara genişletilebilir.