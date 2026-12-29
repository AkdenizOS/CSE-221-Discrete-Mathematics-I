# CSE 221 — Discrete Mathematics I · Ders Bilgisi

## Genel Bilgiler

| Alan | Değer |
|---|---|
| **Ders Kodu** | CSE 221 (MATH 221) |
| **Ders Adı** | Discrete Mathematics I |
| **Bölüm / Program** | Bilgisayar Mühendisliği (İngilizce) — 2. Sınıf, 3. Yarıyıl (Zorunlu) |
| **Kredi / AKTS** | 4 Kredi (T+U: 4+0) · 6 AKTS |
| **Ders Koordinatörü** | Prof. Dr. Melih Günay |
| **Dersi Veren** | Dr. Öğr. Üyesi Murat Ak (`muratak@akdeniz.edu.tr`) |
| **Ders Dili** | İngilizce |
| **Etkileşimli Platform** | [akdenizos.org/lec/cse-221/](https://akdenizos.org/lec/cse-221/) |

## Dersin Amacı

Bilgisayar mühendisliğinde algoritmaların doğruluğunu ispatlarken ve zaman karmaşıklığını hesaplarken sıkça kullanılan temel sayma yöntemlerini, mantıksal çıkarım kurallarını, tümevarımı, tamsayı kuramını, kapsama-dışlama ilkesini, üreten fonksiyonları, özyineleme bağıntılarını ve çizge kuramının temellerini kazandırmak.

## Değerlendirme Politikası (Fall 2023 Syllabus)

| Bileşen | Ağırlık | Kapsam |
|---|---:|---|
| **Vize (Midterm)** | %40 | Sayma temelleri, mantık & niceleyiciler, tümevarım & bölünebilirlik, bağıntı/fonksiyonlar, güvercin yuvası ilkesi |
| **Final** | %60 | Kapsama-dışlama, derangement, kale polinomları, üreten fonksiyonlar, özyineleme bağıntıları, çizge kuramı (ve önceki konulardan ~%30–40) |
| **Bonus (Katılım)** | Ek puan | Ders içi kaliteli soru/katkılar anlık bonus puan olarak sınav notuna eklenir |

## Haftalık Ders Planı

| Hafta | Konu | Grimaldi 5e |
|---:|---|---|
| 1 | Ders kuralları, giriş, toplama ve çarpma kuralları (Rule of Sum & Product) | 1.1 – 1.2 |
| 2 | Permütasyonlar, kombinasyonlar, tekrarlı kombinasyonlar, Catalan sayıları | 1.3 – 1.5 |
| 3 | Önermeler mantığı, mantıksal denklik, çıkarım kuralları, niceleyiciler | 2.1 – 2.5 |
| 4 | İyi sıralama ilkesi, matematiksel tümevarım, özyineleme, bölünebilirlik ve Öklid algoritması | 4.1 – 4.5 |
| 5 | Kartezyen çarpım, bağıntılar, fonksiyonlar, Güvercin Yuvası İlkesi (Pigeonhole Principle) | 5.1 – 5.5 |
| 6 | Özel bağıntılar (yansıyan, simetrik, ters simetrik, geçişli), kısmi sıralama, Hasse diyagramları, denklik bağıntıları | 7.1 – 7.4 |
| 7–8 | Problem çözümü, vize tekrarı ve Vize Haftası | — |
| 9 | Kapsama-Dışlama İlkesi (Principle of Inclusion and Exclusion — PIE), Euler $\varphi$ fonksiyonu | 8.1 – 8.2 |
| 10 | Derangement ($d_n$) ve Kale Polinomları (Rook Polynomials) | 8.3 – 8.5 |
| 11 | Üreten Fonksiyonlar (Generating Functions) ve Genişletilmiş Binom Teoremi | 9.1 – 9.5 |
| 12–13 | Özyineleme Bağıntıları (Recurrence Relations) ve üreten fonksiyonlarla kapalı form çözümü | 10.1 – 10.4 |
| 14 | Çizge Kuramı: yürüyüş/yol/çevrim, iki parçalı çizgeler, topolojik sıralama, ağaçlar, MST (Prim/Kruskal), Dijkstra ve Akış Ağları | 11 – 13 |

## Ders Kaynakları

- **Zorunlu Ders Kitabı:** Ralph P. Grimaldi, *Discrete and Combinatorial Mathematics: An Applied Introduction*, 5th Edition, Pearson (2003) — `resources/books/` altında 3e, 5e ve çözüm kılavuzu mevcuttur.
- **Önerilen Kaynaklar:**
  - Kenneth H. Rosen, *Discrete Mathematics and Its Applications*, 7th Edition, McGraw-Hill (2011)
  - Ronald L. Graham, Donald E. Knuth, Oren Patashnik, *Concrete Mathematics*, 2nd Edition, Addison-Wesley (1994)
  - Charles R. B. Wright / Kenneth A. Ross, *Discrete Mathematics*
- **Resmi Ders Planı:** [`resources/cse-221-syllabus.pdf`](resources/cse-221-syllabus.pdf) ve [`resources/archive/old-notes/V1/dm-2023f-syl.pdf`](resources/archive/old-notes/V1/dm-2023f-syl.pdf)
- **Mantık ve Çıkarım Özeti:** [`resources/notes/Laws-Rules.pdf`](resources/notes/Laws-Rules.pdf)

## Sınavlarda Sık Geçen İngilizce Terimler

- **Rule of Sum / Rule of Product:** Toplama kuralı / Çarpma kuralı
- **Combination with Repetition (Stars and Bars):** Tekrarlı kombinasyon (Yıldız ve çubuk yöntemi)
- **Catalan Numbers:** Catalan sayıları ($C_n = \frac{1}{n+1}\binom{2n}{n}$)
- **Tautology / Contradiction / Contrapositive:** Totoloji / Çelişki / Karşıt ters
- **Rules of Inference (Modus Ponens, Modus Tollens, Syllogism):** Çıkarım kuralları
- **Universal / Existential Specification & Generalization:** Evrensel / Varlıksal özelleme ve genelleme
- **Well-Ordering Principle / Strong Induction:** İyi sıralama ilkesi / Güçlü tümevarım
- **Euclidean Algorithm / Relatively Prime:** Öklid algoritması / Aralarında asal ($\gcd(a,b)=1$)
- **Injection / Surjection / Bijection:** Birebir / Örten / Birebir ve örten
- **Pigeonhole Principle:** Güvercin yuvası ilkesi
- **Inclusion-Exclusion Principle (PIE) / Derangement / Rook Polynomial:** Kapsama-dışlama / Düzensizlik (hiçbir eleman yerinde değil) / Kale polinomu
- **Generating Function / Recurrence Relation:** Üreten fonksiyon / Özyineleme bağıntısı
- **Walk / Trail / Path / Circuit / Cycle:** Yürüyüş / İz / Yol / Devre / Çevrim
- **Bipartite / Chromatic Number / Planar / Topological Order:** İki parçalı / Kromatik sayı / Düzlemsel / Topolojik sıralama
- **Minimum Spanning Tree (MST) / Residual Graph / Max-Flow Min-Cut:** En küçük kapsayan ağaç / Artık çizge / En büyük akış – en küçük kesim
