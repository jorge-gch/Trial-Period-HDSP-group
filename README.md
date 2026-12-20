# HDSP Research Group — Trial Period Laboratories

This repository contains the laboratory notebooks, written LaTeX reports, and supporting figures developed during my trial period with the **HDSP Research Group** (Universidad Industrial de Santander).

## Laboratories

### 1. Optimization and Inverse Problems (`optimization-inverse-problems/`)

- **Notebook:** [`optimization-inverse-problems/lab2.ipynb`](optimization-inverse-problems/lab2.ipynb) — Laboratory 2, covering 1D/2D optimization exercises, the numerical comparison between pseudoinverse and least-squares methods, image deconvolution (explicit Gaussian blur matrix, instability of direct inversion, and a TSVD/Tikhonov regularization preview), and noisy deblurring with a sparse wavelet prior solved via ISTA.
- **Written Report:** [`optimization-inverse-problems/report/main.pdf`](optimization-inverse-problems/report/main.pdf) (LaTeX source in [`main.tex`](optimization-inverse-problems/report/main.tex), compilation notes in [`report/README.md`](optimization-inverse-problems/report/README.md)).

### 2. Deep Learning and Inverse Problems (`deep-learning-inverse-problems/`)

- **Notebook:** [`deep-learning-inverse-problems/Implementation_exercises_DL.ipynb`](deep-learning-inverse-problems/Implementation_exercises_DL.ipynb) — PyTorch implementation exercises structured in three parts:
  - **Part A (Linear Layers):** Explicit forward pass and tensor-shape verification (`A1`), ReLU vs. Sigmoid activation analysis (`A2`), and gradient-descent regression for Celsius-to-Fahrenheit conversion with unnormalized vs. standardized MSE contour analysis (`A3`).
  - **Part B (Multilayer Perceptrons):** FashionMNIST classification with confusion matrix, learned first-layer weight templates, and confident misclassification analysis (`B1`), plus a small-data overfitting and regularization study comparing unregularized, Dropout, and Weight Decay models (`B2`).
  - **Part C (Convolutional Neural Networks & Deblurring):** CNN vs. MLP classification on MNIST (`C1`), learned $3 \times 3$ kernel and hierarchical feature-map inspection including dead-ReLU diagnostics (`C2`), and Gaussian image deblurring ($9 \times 9$, $\sigma = 2.0$) solved with **`DeblurCNN`** — a compact 59,137-parameter residual U-Net evaluated with PSNR and SSIM across all 10,000 MNIST test digits (`C3`).
- **Written Report:** [`deep-learning-inverse-problems/report/report.pdf`](deep-learning-inverse-problems/report/report.pdf) (LaTeX source in [`main.tex`](deep-learning-inverse-problems/report/main.tex) and figures in [`report/figures/`](deep-learning-inverse-problems/report/figures/)).
- **Architecture Diagrams (`DeblurCNN`):** [`deep-learning-inverse-problems/diagrams/`](deep-learning-inverse-problems/diagrams/) — Paper-style 3D U-Net diagrams of the Part C3 network:
  - **TikZ / LaTeX (vector):** [`deblurcnn_architecture.tex`](deep-learning-inverse-problems/diagrams/deblurcnn_architecture.tex), [`preamble.tex`](deep-learning-inverse-problems/diagrams/preamble.tex), compiled vector [`deblurcnn_architecture.pdf`](deep-learning-inverse-problems/diagrams/deblurcnn_architecture.pdf) (integrated into the report as Figure 13), and [`deblurcnn_architecture.preview.png`](deep-learning-inverse-problems/diagrams/deblurcnn_architecture.preview.png).
  - **Draw.io (editable XML):** [`deblurcnn_architecture.drawio`](deep-learning-inverse-problems/diagrams/deblurcnn_architecture.drawio).

## Repository Structure

```text
.
├── README.md
├── optimization-inverse-problems/
│   ├── lab2.ipynb
│   └── report/
│       ├── README.md
│       ├── main.tex
│       ├── main.pdf
│       └── figures/
└── deep-learning-inverse-problems/
    ├── Implementation_exercises_DL.ipynb
    ├── results/
    ├── diagrams/
    │   ├── deblurcnn_architecture.tex
    │   ├── preamble.tex
    │   ├── deblurcnn_architecture.pdf
    │   ├── deblurcnn_architecture.preview.png
    │   └── deblurcnn_architecture.drawio
    └── report/
        ├── main.tex
        ├── report.pdf
        └── figures/
```
