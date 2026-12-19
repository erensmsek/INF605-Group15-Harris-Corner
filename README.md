# Harris Corner Detector – INF605 Group 15

Final project for INF605 Fundamentals of Image Processing.
We study and implement the corner detector from:

> C. Harris and M. Stephens, "A combined corner and edge detector," in *Proc. 4th Alvey Vision Conference*, Manchester, U.K., 1988, pp. 147–151, doi: 10.5244/C.2.23.
> [Paper (PDF)](https://bmva-archive.org.uk/bmvc/1988/avc-88-023.pdf) · local copy: [`paper/`](paper/Harris_Stephens_1988_A_Combined_Corner_and_Edge_Detector.pdf) (BMVA archive scan; source of the quotes and figures in our slides)

## Team

| # | Name | GitHub |
|---|------|--------|
| 1 | Eren Şimşek (contact) | [@erensmsek](https://github.com/erensmsek) |
| 2 | Mert Oğuz Mirzaoğlu | [@mertmrz](https://github.com/mertmrz) |
| 3 | Muhammet Şimşek | [@muhametsmsek](https://github.com/muhametsmsek) |
| 4 | Ahmetcan Karabulut | [@ackrbulut11](https://github.com/ackrbulut11) |
| 5 | Yunus Emre Erdoğan | [@Yunus1942](https://github.com/Yunus1942) |

## What we implement

- Image gradients with our own Sobel kernels
- Structure tensor (second moment matrix) with a Gaussian window
- Corner response `R = det(M) - k * trace(M)^2`
- Thresholding and non-maximum suppression
- Corner matching between two views of the same scene
- Repeatability under rotation and brightness change
- Comparison with `cv2.cornerHarris` (used for comparison only)

## Notebook sections and responsibilities

| Section | Content | Responsible |
|---------|---------|-------------|
| 0–2 | Setup, test images, Sobel gradients | Eren Şimşek |
| 3–4 | Structure tensor (Gaussian window), eigenvalues, corner response R, effect of k and σ | Mert Oğuz Mirzaoğlu |
| 5–6 | Thresholding and non-maximum suppression, full detector; reproducing Figures 4–6 of the paper (Moravec vs. Harris, eigenvalue plot, corner/edge map) | Muhammet Şimşek |
| 7–8 | Experiments on our own photos (threshold, k, σ); corner matching between two views with NCC | Ahmetcan Karabulut |
| 9–10 | Repeatability under rotation and brightness change; comparison with `cv2.cornerHarris` | Yunus Emre Erdoğan |
| 11 | Conclusion, final report, integration | Eren Şimşek |

## Library rule

The detector is written with NumPy; `cv2.filter2D` is only used as a general convolution.
`cv2.cornerHarris` is called only in Section 10 to compare results. `cv2.warpAffine`, `cv2.warpPerspective`
and `cv2.resize` are only used to create test images (rotated / warped views, smaller photos), not inside the detector.

## Repository layout

```
harris_corner_detector.ipynb   main notebook
data/                          test images (shapes.png is ours; camera.png and checkerboard.png are
                               scikit-image sample data; scene_a.jpg / scene_b.jpg are our own photos)
results/                       figures saved by the notebook
paper/                         the paper (PDF, copy from the BMVA archive)
slides/                        Week 13 paper presentation (PDF + PPTX with speaker notes),
                               Week 14 code presentation and demo (PDF + PPTX)
slides/rehberler_tr/           speaking guides for the team (Turkish): who presents what, quotes, Q&A prep
report/                        final report (PDF)
report/printed_copies/         one print-ready copy per member (personal cover page + final report)
exercises/                     weekly course exercise scripts
progress.md                    progress tracking (done / to do)
requirements.txt
```

## How to run

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook harris_corner_detector.ipynb
```

Run all cells from top to bottom (*Kernel → Restart & Run All*). The whole notebook takes a few seconds.
If `data/scene_a.jpg` and `data/scene_b.jpg` are missing, Sections 7–8 fall back to a synthetic second view of `camera.png`.

## AI usage

AI tools were used for assistance during this project. The full disclosure is given in the final report.
