# 14. hafta demo: kim hangi hücreyi çalıştırıyor?

Numaralar, derste **Kernel → Restart Kernel and Run All Cells** yapıldıktan sonra kod hücrelerinin solunda görünen `[1]`–`[34]` sayılarıdır. `[1]` yalnızca Google Colab için repo indirme hücresidir; bilgisayarda çalışınca hiçbir şey yazdırmaz.
Bir hücre yeniden çalıştırılınca numarası büyür (ör. `[35]` olur). O yüzden hücreyi **bölüm başlığından ve ilk satırından** da tanıyın.

Kurallar:
- Derse girince önce bir kez "Restart Kernel and Run All Cells" yapın (yaklaşık 10 saniye). Sonraki hücreler öncekilerin tanımladığı fonksiyonları kullanır; sırayla çalışmış olmaları gerekir.
- Kendi bölümünüzde hücreye tıklayıp **Shift + Enter** ile yeniden çalıştırın, çıktıyı açıklayın.
- Parametre sorusu gelirse (k, sigma, eşik) sayıyı değiştirip yine Shift + Enter.

## 1. Eren: §0–2 (yükleme, Sobel gradyanları) ve §11 (sonuç)

| Hücre | Bölüm | İlk satır / içindeki fonksiyonlar | Ne gösterilir |
|---|---|---|---|
| [1] | Colab | `# Google Colab only: ...` | yalnızca Colab'da repoyu indirir; bilgisayarda boş geçer |
| [2] | §0 Setup | `import numpy as np` | kütüphaneler |
| [3] | §1 Loading | `def load_gray(path):` · `load_gray`, `show_images` | görüntü okuma fonksiyonu |
| [4] | §1 | `names = ["shapes.png", "checkerboard.png", "camera.png"]` | üç test görüntüsü |
| [5] | §2 Sobel | `SOBEL_X = np.array(...)` · `image_gradients` | kendi Sobel çekirdeklerimiz |
| [6] | §2 | `slope = 0.01` | rampa testi: Ix = 8·eğim, Iy = 0 |
| [7] | §2 | `const = np.full((40, 40), 0.7)` · `sobel_x_numpy` | sabit görüntü testi, filter2D = NumPy |
| [8] | §2 | `def plot_gradients(img, title):` | **üç görüntünün Ix, Iy ve büyüklük şekilleri** |
| [9] | §2 | `ix, iy = gradients["shapes.png"]` | shapes.png'de kenar ve köşede gradyan ayrıntısı |
| [34] | §11 Conclusion | `summary = [` | **sonuç tablosu** (notebook'un en sonu) |

## 2. Mert: §3–4 (yapı tensörü, özdeğerler, R)

| Hücre | Bölüm | İlk satır / içindeki fonksiyonlar | Ne gösterilir |
|---|---|---|---|
| [10] | §3 | `def gaussian_kernel(sigma):` · `gaussian_kernel`, `structure_tensor` | Gauss penceresi ve M |
| [11] | §3 | `g15 = gaussian_kernel(1.5)` | çekirdek kontrolleri (toplam 1, simetrik, merkez en büyük) |
| [12] | §3 A, B, C | `SIGMA = 1.5` | **A, B, C şekilleri** |
| [13] | §3 Eigenvalues | `def eigenvalues(a, b, c):` | düz / kenar / köşe pikselinin α, β değerleri |
| [14] | §4 R | `K = 0.05` · `harris_response` | R = Det − k·Tr², üç pikseldeki R |
| [15] | §4 R map | `from matplotlib.colors import ...` · `show_response`, `classify` | **R haritası ve sınıflandırma** |
| [16] | §4 k ve σ | `img = images["camera.png"]` | **k ve σ'nın etkisi** |

## 3. Muhammet: §5–6 (eşik + NMS, makale şekilleri)

| Hücre | Bölüm | İlk satır / içindeki fonksiyonlar | Ne gösterilir |
|---|---|---|---|
| [17] | §5 | `def non_max_suppression(r, radius=1):` · `non_max_suppression`, `detect_corners` | NMS fonksiyonu |
| [18] | §5 | `t = np.zeros((9, 9))` | NMS testi (tek tepe, plato, ikinci tepe) |
| [19] | §5 Complete detector | `def harris(img, sigma=1.5, k=0.05, ...` · `harris`, `plot_corners` | tüm dedektör tek fonksiyonda; **üç test görüntüsünde bulunan köşeler** |
| [20] | §5 | `shapes_img = (images["shapes.png"] * 255)...` | **11 köşe, gerçek köşeye en fazla 1,4 px** |
| [21] | §6.1 Şekil 5 | `t_lo = ((1 - 2 * K) - ...` | **(α, β) düzlemi** |
| [22] | §6.2 Şekil 4 | `def make_test_image(...)` · `make_test_image`, `moravec_response`, `on_line`, `on_circle` | **Moravec vs Harris: çemberde 44 → 0** |
| [23] | §6.3 Şekil 6 | `def thin_edges(r, ix, iy, ...)` · `thin_edges`, `corner_edge_map` | köşe bölgeleri + ince kenarlar |

## 4. Ahmetcan: §7–8 (kendi fotoğraflarımız, eşleştirme)

| Hücre | Bölüm | İlk satır / içindeki fonksiyonlar | Ne gösterilir |
|---|---|---|---|
| [24] | §7 | `def load_photo(path, max_width=640):` | fotoğraf çifti (view A / view B) |
| [25] | §7 | `thresholds = [0.001, 0.003, 0.01, 0.03, 0.1]` | **eşik, k, σ eğrileri** |
| [26] | §7 | `settings = [(1.0, 0.05), (1.5, 0.05), ...` | 2×3 ayar ızgarası |
| [27] | §8 | `def patch_descriptors(img, pts, size=11):` · `patch_descriptors`, `match_ncc`, `draw_matches` | **NCC eşleşmeleri (94 eşleşme)** |
| [28] | §8 | `if H_true is not None and len(matches):` | kabul edilen eşleşmelerin medyan NCC'si: 0,952 |

## 5. Yunus: §9–10 (tekrarlanabilirlik, OpenCV karşılaştırması)

| Hücre | Bölüm | İlk satır / içindeki fonksiyonlar | Ne gösterilir |
|---|---|---|---|
| [29] | §9 | `def repeatability(pts_1, pts_2, transform, ...)` · `repeatability`, `rotate` | tekrarlanabilirlik ölçüsü; np.rot90 ile %100 |
| [30] | §9 | `angles = np.arange(0, 181, 15)` | **döndürme eğrisi, ortalama %97,5** |
| [31] | §9 Brightness | `identity = lambda p: p.astype(np.float64)` | **parlaklık: göreli eşik %100, sabit eşik %4,8** |
| [32] | §10.1 | `import time` | aynı pencereyle cv2.cornerHarris ile birebir uyum |
| [33] | §10.2 | `def timed(f, repeat=5):` | **varsayılan ayarlar: 467 / 665 köşe, %87,2 ortak, 8,5 ms / 1,2 ms** |

Notebook dosyası: `harris_corner_detector.ipynb` (repo kök klasörü). Toplam 34 kod hücresi (ilki yalnızca Colab için).
