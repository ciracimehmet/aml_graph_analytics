# AML Graph Analytics: Finansal İşlem Ağlarında Grafik Analitiği ve Makine Öğrenmesi

Bu proje, finansal işlem kayıtlarını bir hesap ağına dönüştürerek grafik analitiği (Graph Analytics), düğüm gömmeleri (Node Embeddings) ve makine öğrenmesi yöntemlerinin hesap seviyesindeki sınıflandırma performansını incelemek amacıyla hazırlanmıştır.

Çalışmanın odağı, bir hesabı yalnızca kendi işlem özellikleriyle değil, finansal ağ içerisindeki bağlantıları ve konumuyla birlikte değerlendirmektir.

> **Önemli:** Bu çalışma araştırma ve eğitim amaçlı bir prototiptir. Bulgular, gerçek bir bankacılık ortamında doğrudan kullanılabilecek bir AML çözümünün doğrulaması olarak değerlendirilmemelidir.

## İçindekiler

- [Projenin amacı](#projenin-amacı)
- [Veri seti](#veri-seti)
- [Çalışmanın akışı](#çalışmanın-akışı)
- [Kullanılan teknolojiler](#kullanılan-teknolojiler)
- [Kurulum](#kurulum)
- [Proje yapısı](#proje-yapısı)
- [Yöntem ve model karşılaştırmaları](#yöntem-ve-model-karşılaştırmaları)
- [Deney sonuçları](#deney-sonuçları)
- [Önemli metodolojik notlar ve sınırlılıklar](#önemli-metodolojik-notlar-ve-sınırlılıklar)
- [Tekrarlanabilirlik](#tekrarlanabilirlik)
- [Kaynaklar](#kaynaklar)

## Projenin amacı

Finansal işlem verilerinde hesaplar arasındaki ilişkiler, tekil işlem veya hesap özellikleriyle kolayca fark edilemeyen örüntüler içerebilir. Bu projede:

1. İşlem kayıtlarından yönlü bir hesap ağı oluşturulması,
2. Hesapların ağ yapısını tanımlayan grafik özniteliklerinin çıkarılması,
3. Rastgele yürüyüşler ve Word2Vec kullanılarak hesap vektörlerinin üretilmesi,
4. Grafik öznitelikleri ve embedding özelliklerinin makine öğrenmesi modellerinde karşılaştırılması,
5. Sınırlı inceleme kapasitesi senaryosunda Top-K performansının değerlendirilmesi

hedeflenmiştir.

## Veri seti

Çalışmada IBM AML araştırmaları kapsamında kullanılan sentetik finansal işlem veri setinden yararlanılmıştır.

- [IBM AML-Data GitHub deposu](https://github.com/IBM/AML-Data)
- [Kaggle – IBM Transactions for Anti Money Laundering (AML)](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml)

Veri seti bu depoya dahil edilmemiştir. İlgili kaynaktan indirilerek proje içindeki uygun veri klasörüne yerleştirilmelidir. Veri setinin kullanım koşulları ve lisansı için orijinal kaynağı kontrol edin.

Bu deneyde kullanılan veri dönemi 1–18 Eylül 2022 aralığıdır. Analiz kapsamında yaklaşık:

- 5,078,345 işlem kaydı,
- 515,088 farklı hesap,
- 5,177 etiketli işlem

bulunmaktadır.

Veri setindeki etiketler sentetik senaryonun etiketleridir. Bir hesabın etiketli bir işleme katılmış olması, tek başına o hesabın suç işlediği anlamına gelmez.

## Çalışmanın akışı

### 1. Veri hazırlama

Büyük işlem dosyalarının sorgulanması ve dönüştürülmesinde DuckDB ve Parquet kullanılmıştır. Veri hazırlama ve sayısal işlemlerde Pandas ve NumPy'dan yararlanılmıştır.

### 2. Hesap ağının oluşturulması

Her hesap bir düğüm (Node), hesaplar arasındaki para transferi ilişkisi ise yönlü bir kenar (Directed Edge) olarak modellenmiştir.

Aynı gönderen-alıcı hesap çifti arasındaki işlemler gruplanarak kenar bazında özetlenmiştir. Self-loop olarak adlandırılan, başlangıç ve bitiş düğümü aynı olan kenarlar analiz grafiğinden çıkarılmıştır.

Self-loop kayıtlarının ham verideki iş anlamı ayrıca doğrulanmadan bunları gerçek bir kendi kendine para transferi olarak yorumlamamak gerekir.

### 3. Grafik özniteliklerinin çıkarılması

graph kullanıl arak aşağıdaki öznitelikler hesaplanmıştır:

| Öznitelik | Açıklama |
|---|---|
| `InDegree` | Hesaba gelen farklı bağlantıların sayısı |
| `OutDegree` | Hesaptan çıkan farklı bağlantıların sayısı |
| `TotalDegree` | Gelen ve giden bağlantıların toplamı |
| `PageRank` | Hesabın ağ içerisindeki göreli önemini ölçen skor |
| `Betweenness` | Hesabın düğümler arasındaki en kısa yollarda köprü olma derecesi |
| `CommunitySize` | Hesabın yer aldığı topluluğun büyüklüğü |

Topluluk tespitinde Leiden algoritması kullanılmıştır. Topluluk kimliği (`CommunityID`) doğrudan model girdisi olarak kullanılmamıştır; bunun yerine topluluk büyüklüğü değerlendirilmiştir.

Veri hacmi nedeniyle Betweenness hesabı örneklemeye dayalı yaklaşık bir yöntemle gerçekleştirilmiştir. Bu nedenle değerler tam merkeziyet ölçümleri olarak yorumlanmamalıdır.

### 4. Hesap embedding'lerinin üretilmesi

Hesapların ağ bağlamlarını vektörlerle temsil etmek amacıyla yönlü rastgele yürüyüşler (Random Walks) oluşturulmuş ve Gensim Word2Vec kullanılmıştır.

Bu uygulamada yürüyüşler yalnızca giden kenarları izlemekte ve sonraki düğüm eşit olasılıkla seçilmektedir. Dolayısıyla bu yaklaşım, Node2Vec'in tüm geçiş yanlılıklarını uygulayan standart bir yapılandırma değildir; yön bilgisini koruyan, DeepWalk benzeri bir başlangıç yaklaşımıdır.

Üretilen hesap temsilleri 64 boyutludur. Yeterli yürüyüş bağlamı oluşmayan hesaplar için embedding bilgisinin bulunmayabileceği dikkate alınmalıdır.

### 5. Makine öğrenmesi

Hesap seviyesinde pozitif etiket, hesabın en az bir etiketli işleme gönderen veya alıcı olarak katılması üzerinden tanımlanmıştır.

Üç farklı özellik kümesi karşılaştırılmıştır:

| Model | Kullanılan özellikler |
|---|---|
| Graph Only | 6 grafik özniteliği |
| Node2Vec Only | 64 embedding boyutu |
| Graph + Node2Vec | 6 grafik özniteliği + 64 embedding boyutu |

Modelleme ve değerlendirme aşamasında Scikit-learn kullanılmıştır. Sınıf dengesizliği nedeniyle PR-AUC (Average Precision) metriğine özellikle odaklanılmıştır.

## Kullanılan teknolojiler

| Teknoloji | Kullanım amacı |
|---|---|
| Python | Analiz ve modelleme dili |
| DuckDB | Büyük veri üzerinde sorgulama ve gruplama |
| Parquet / PyArrow | Kolon bazlı veri saklama ve okuma |
| Pandas | Veri hazırlama ve tablo işlemleri |
| NumPy | Sayısal hesaplamalar |
| igraph | Grafik oluşturma ve ağ analizi |
| Gensim | Word2Vec ve embedding üretimi |
| Scikit-learn | Model eğitimi ve performans değerlendirmesi |
| Matplotlib | Grafik ve sonuç görselleştirmeleri |

## Kurulum

Python ortamınızı oluşturduktan sonra proje bağımlılıklarını yükleyin:

```bash
pip install -r requirements.txt
```

Önerilen yaklaşım, projeyi ayrı bir sanal ortamda çalıştırmaktır.

### Sanal ortam oluşturma

Windows:

```powershell
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
```

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Proje yapısı

Aşağıdaki yapı önerilen depo düzenidir. Notebook ve Python dosyalarının adları, depoya eklenecek gerçek dosyalarla eşleştirilmelidir.

```text
aml-graph-analytics/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_graph_construction.ipynb
│   ├── 03_graph_features.ipynb
│   ├── 04_node_embeddings.ipynb
│   ├── 05_model_training.ipynb
│   └── 06_model_evaluation.ipynb
│
├── src/
│   ├── data_processing.py
│   ├── graph_analysis.py
│   ├── embeddings.py
│   └── modeling.py
│
└── images/
```

Büyük veri dosyaları, üretilmiş embedding dosyaları ve ara çıktılar Git deposuna eklenmemelidir. Bunların nasıl edinileceği veya üretileceği `data/README.md` dosyasında açıklanabilir.

## Deney sonuçları

### Beş farklı rastgele bölme ile model karşılaştırması

Aşağıdaki değerler beş farklı rastgele doğrulama bölmesinden elde edilen ortalama sonuçlardır.

| Model | Ortalama PR-AUC | PR-AUC standart sapması | Ortalama ROC-AUC |
|---|---:|---:|---:|
| Graph Only | **0.09135** | 0.00383 | **0.83269** |
| Graph + Node2Vec | 0.08787 | 0.00569 | 0.83182 |
| Node2Vec Only | 0.04966 | 0.00347 | 0.76323 |

Bu deneyde Graph Only modeli ortalama PR-AUC açısından en yüksek sonucu vermiştir. Embedding özelliklerinin tek başına kullanıldığı model daha düşük performans göstermiştir.

### Özellik çıkarma (ablation) deneyi

Her seferinde bir grafik özniteliği çıkarılarak model yeniden eğitilmiştir. Beş farklı rastgele bölme üzerinden elde edilen ortalama PR-AUC sonuçları:

| Senaryo | Ortalama PR-AUC |
|---|---:|
| Tüm grafik öznitelikleri | **0.09135** |
| PageRank çıkarıldığında | 0.07962 |
| Betweenness çıkarıldığında | 0.07966 |
| InDegree çıkarıldığında | 0.08056 |
| CommunitySize çıkarıldığında | 0.08138 |
| OutDegree çıkarıldığında | 0.08560 |
| TotalDegree çıkarıldığında | 0.09083 |

Bu deneyde PageRank ve Betweenness çıkarıldığında performans düşüşü daha belirgin olmuştur. TotalDegree çıkarıldığında ise değişim sınırlı kalmıştır. Bu sonuçlar, özelliklerin bu veri seti ve model üzerindeki katkısını gösterir; evrensel veya nedensel bir önem sıralaması değildir.

### Top-K değerlendirmesi

Sınırlı inceleme kapasitesini temsil etmek amacıyla model skoruna göre en yüksek puanlı ilk K hesap değerlendirilmiştir. Aşağıdaki sonuçlar, test kümesindeki bilinen pozitif etiketler üzerinden hesaplanmıştır.

| İnceleme kapasitesi | Graph Only | Node2Vec Only | Graph + Node2Vec |
|---:|---:|---:|---:|
| İlk 500 | 76 | 89 | **90** |
| İlk 1.000 | 120 | 124 | **139** |
| İlk 2.000 | 200 | 172 | **225** |
| İlk 5.000 | 390 | 313 | **403** |

Birleşik model, incelenen dört Top-K kapasitesinin tamamında en fazla bilinen pozitif hesabı ilk sıralara taşımıştır.

> **Deneylerin karşılaştırılması hakkında:** Beş seed ile yapılan doğrulama deneyi, eşik optimizasyonu ve Top-K test deneyi farklı veri bölme ve eğitim düzenlerine sahiptir. Bu nedenle farklı deney gruplarındaki metrikler doğrudan aynı koşullarda elde edilmiş gibi karşılaştırılmamalıdır.

## Önemli metodolojik notlar ve sınırlılıklar

- **Sentetik veri:** Sonuçlar sentetik bir veri setine aittir. Gerçek finansal işlem verilerinde aynı performansın elde edileceği varsayılamaz.
- **Etiket tanımı:** Pozitif hesap, en az bir etiketli işleme katılmış hesaptır. Bu tanım suçluluk veya kasıt anlamına gelmez.
- **Etiketlenmemiş hesaplar:** Etiketi olmayan hesapların tamamı kesin olarak normal kabul edilemez.
- **Zamansal doğrulama:** Bu çalışmadaki grafik ve embedding temsilleri tüm işlem dönemi kullanılarak oluşturulmuştur. Bu nedenle sonuçlar, yalnızca geçmiş veriden gelecekteki işlemleri tahmin eden bağımsız bir zamansal test olarak değerlendirilmemelidir.
- **Transdüktif değerlendirme:** Hesapların ağ yapısı modelleme öncesinde tüm grafik üzerinden oluşturulduğundan test hesaplarının bağlantı yapısı da temsil sürecinde yer almıştır. Test etiketleri model eğitiminde kullanılmamış olsa da bu düzen, tamamen yeni ve gelecekte oluşacak bir ağ üzerinde tahmin senaryosuyla aynı değildir.
- **Sınıf dengesizliği:** Pozitif hesap oranı yaklaşık %1,23'tür. Bu nedenle Accuracy tek başına yeterli bir değerlendirme metriği değildir.
- **Eşik seçimi:** En uygun karar eşiği, yalnızca F1 skoruna göre değil, operasyonel inceleme kapasitesi ve yanlış pozitif/yanlış negatif maliyetleri dikkate alınarak belirlenmelidir.
- **Betweenness:** Hesaplama örneklemeye dayalı yaklaşık bir yöntemle yapılmıştır.
- **Embedding yaklaşımı:** Kullanılan yönlü ve eşit olasılıklı yürüyüş yaklaşımı, standart Node2Vec algoritmasının tüm parametrelerini uygulamaz.

## Tekrarlanabilirlik

Deneyleri yeniden çalıştırırken aşağıdaki noktaları kontrol edin:

1. Veri setini orijinal kaynağından edinin ve beklenen dosya yoluna yerleştirin.
2. Notebook'lardaki dosya yollarını kendi ortamınıza göre düzenleyin.
3. Rastgele bölme deneylerinde kullanılan seed değerlerini koruyun.
4. Model parametrelerini ve özellik kümelerini değiştirdiğinizde sonuçları ayrı deneyler olarak kaydedin.
5. Büyük ara dosyaları ve veri setlerini Git deposuna eklemek yerine yeniden üretim adımlarını belgeleyin.

Bu depoda raporlanan sonuçlar, belirtilen veri seti, özellik tanımları, veri bölmeleri ve model ayarları kapsamında elde edilmiştir. Ortam veya veri işleme adımlarındaki farklılıklar sonuçları değiştirebilir.

## Kaynaklar

1. IBM AML-Data. [GitHub Repository](https://github.com/IBM/AML-Data)
2. Traag, V. A., Waltman, L., & van Eck, N. J. (2019). *From Louvain to Leiden: guaranteeing well-connected communities.* Scientific Reports, 9, 5233. [https://doi.org/10.1038/s41598-019-41695-z](https://doi.org/10.1038/s41598-019-41695-z)
3. Perozzi, B., Al-Rfou, R., & Skiena, S. (2014). *DeepWalk: Online Learning of Social Representations.* KDD 2014. [Google Research](https://research.google/pubs/deepwalk-online-learning-of-social-representations/)
4. Brin, S., & Page, L. (1998). *The Anatomy of a Large-Scale Hypertextual Web Search Engine.* [https://doi.org/10.1016/S0169-7552(98)00110-X](https://doi.org/10.1016/S0169-7552(98)00110-X)
5. Freeman, L. C. (1977). *A Set of Measures of Centrality Based on Betweenness.* Sociometry, 40(1), 35–41. [https://doi.org/10.2307/3033543](https://doi.org/10.2307/3033543)
6. [DuckDB Documentation](https://duckdb.org/docs/)
7. [Python igraph Documentation](https://python.igraph.org/en/main/)
8. [NumPy Documentation](https://numpy.org/doc/)
9. [Gensim Word2Vec Documentation](https://radimrehurek.com/gensim/models/word2vec.html)
10. [Scikit-learn Documentation](https://scikit-learn.org/stable/)

---

Bu depo, grafik analitiği ve makine öğrenmesi yöntemlerini finansal işlem ağları üzerinde incelemek isteyenler için araştırma ve öğrenme amaçlı hazırlanmıştır.
