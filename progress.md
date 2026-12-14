# INF605 – Grup 15: Harris Köşe Dedektörü — İlerleme Durumu

_Son güncelleme: 3 Aralık 2026_

## Proje

INF605 Görüntü İşleme Temelleri dersinin final projesi. Konu, Harris & Stephens (1988) *"A combined corner and edge detector"* makalesindeki köşe dedektörünü sıfırdan yazmak ve deneylerle incelemek.

Adımlar:
1. Görüntü türevleri $I_x$, $I_y$ (Sobel)
2. Gauss penceresiyle yapı tensörü $M$
3. Köşe cevabı $R = \det(M) - k \cdot \text{trace}(M)^2$
4. Eşikleme ve non-maximum suppression

`cv2.cornerHarris` yalnızca karşılaştırma için kullanılacak.

- Ana dosya: `harris_corner_detector.ipynb`

**Genel durum:** notebook'un 0–2. bölümleri repoda; 13. hafta sunumu hazır (`slides/`). 3–11. bölümler aşağıdaki sırayla, her üye kendi hesabından yükleyecek.

---

## ✅ Yapılanlar

### Repo ve altyapı
- [x] Proje klasör yapısı: `data/`, `results/`, `slides/`, `report/`
- [x] `README.md`: makale referansı, takım tablosu (GitHub kullanıcı adlarıyla), kurulum ve çalıştırma talimatı
- [x] `requirements.txt` ve `.gitignore`
- [x] Sanal ortam (`.venv`)

### 0. Kurulum
- [x] Kütüphane importları, `DATA_DIR` ve `RESULTS_DIR` tanımları

### 1. Test görüntülerinin yüklenmesi
- [x] `load_gray()`: görüntüyü gri tonlu, `float64` ve [0, 1] aralığında okuyor
- [x] `show_images()`: görüntüleri yan yana gösteren yardımcı fonksiyon
- [x] Test görüntüleri:
  - `shapes.png`: grubun kendi çizdiği sentetik sahne (düz bölge, kenar, köşe ve daire)
  - `checkerboard.png`: skimage'den
  - `camera.png`: skimage'den

### 2. Görüntü gradyanları (Sobel)
- [x] Sobel çekirdekleri elle tanımlandı (`SOBEL_X`, `SOBEL_Y`)
- [x] `image_gradients()`: `cv2.filter2D` ve yansıtmalı sınır kullanıyor
- [x] Doğrulama testleri:
  - [x] Rampa görüntüsünde $I_x = 8s$ ve $I_y = 0$
  - [x] Sabit görüntüde iki türev de 0
  - [x] `filter2D` sonucu NumPy slicing ile elle yazılan Sobel'le aynı
- [x] `plot_gradients()`: $I_x$, $I_y$ ve gradyan büyüklüğü
- [x] $I_x^2$, $I_y^2$, $I_xI_y$ görselleştirmesi
- [x] 10. hafta ilerleme raporu figürü: `results/week10_gradients_shapes.png`

### 13. hafta sunumu
- [x] 17 slaytlık sunum (PDF): `slides/INF605_Group15_Harris_Presentation.pdf`
- [x] Konuşmacı dağılımı: her üye kendi kod bölümünü anlatıyor (~95 sn/kişi), son slaytta AI beyanı

---

## ⏳ Yapılacaklar (14. hafta: final ve demo)

### Notebook bölümleri ve sorumlular (yükleme sırası)

| Sıra | Bölüm | Sorumlu | Durum |
|------|-------|---------|-------|
| 1 | 3. Yapı tensörü, 4. Köşe cevabı R | Mert | [x] |
| 2 | 5. Eşikleme + NMS, 6. Makaleden sonuçlar (Moravec–Harris, Şekil 4–6) | Muhammet | [x] |
| 3 | 7. Kendi fotoğraflarımızla deneyler, 8. İki görüntü arası eşleştirme (+ `data/scene_a.jpg`, `scene_b.jpg`) | Ahmetcan | [x] |
| 4 | 9. Tekrarlanabilirlik, 10. `cv2.cornerHarris` karşılaştırması | Yunus | [x] |
| 5 | 11. Sonuç, final raporu (`report/`), son kontrol | Eren | [x] |

Her üye yüklemeden önce `git pull` yapar, notebook'u **Restart & Run All** ile hatasız çalıştırır, sonra commit + push eder.
Bir önceki kişi "yükledim" demeden sıradaki kişi yüklemez (notebook dosyası çakışmasın diye).

### Teslim edilecekler
- [x] Final raporu (PDF): `report/INF605_Group15_Final_Report.pdf`, yöntem, sonuçlar, kim ne yaptı, ayrıntılı yapay zekâ beyanı, ilk sayfada repo linki
- [x] Sonuç figürleri `results/` klasöründe
- [x] Notebook'un baştan sona hatasız çalıştığının son kontrolü (14 Aralık: 0 hata)
- [ ] Classroom'a teslim (14. hafta dersinden önce) ve canlı demo

---

## Sıradaki adım

Tüm bölümler ve final raporu yüklendi. Kalan: Classroom teslimi (rapor PDF'i + repo linki) ve 14. hafta canlı demo.
