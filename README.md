<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h3 align="center">Image Compression Fundamentals</h3>

  <p align="center">
    Measures the effect of JPEG compression and explores basic image operations
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/image-compression-fundamentals/issues">Report Bug</a>
    ·
    <a href="https://github.com/belarminooO/image-compression-fundamentals/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features--key-highlights">Features & Key Highlights</a></li>
      </ul>
    </li>
    <li><a href="#methodology">Methodology</a></li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation--running-locally">Installation & Running Locally</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

**Image Compression Fundamentals** answers a practical question: how much space do we save when an image is compressed, and how much quality do we lose?

The notebook starts with an original TIFF image and saves it as JPEG with two quality levels. Then it compares the three files with numbers and not only with the eyes: size, compression ratio, **signal-to-noise ratio (SNR)** and **peak signal-to-noise ratio (PSNR)**. Both metrics are implemented with NumPy from their formulas. The second part explores how an image is stored, with grayscale conversion, histograms and a black and white version.

The project was developed from scratch in **2025** for the *Multimedia Signal Coding (Codificação de Sinais Multimédia)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**, in collaboration with **[Guilherme Graça](https://github.com/GuilhermeGraca)** and **Martim Ramos**.

<div align="center">
  <img src="preview/results.png" alt="File sizes, image quality and grayscale histogram" width="800">
  <br>
  <em>File sizes, image quality and grayscale histogram</em>
</div>

> [!NOTE]
> The notebook is written in Portuguese. The SNR and PSNR calculations were corrected after the course.

### Built With

* ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
* ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
* ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
* ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
* ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**JPEG Comparison:** the same image is saved with two quality levels.

| Version | Size | Compression | SNR | PSNR |
| --- | --- | --- | --- | --- |
| Original TIFF | 786,572 bytes | 1:1 | - | - |
| JPEG, quality 80 | 44,124 bytes | 17.8:1 | 28.5 dB | 33.6 dB |
| JPEG, quality 10 | 9,566 bytes | 82.2:1 | 22.4 dB | 27.5 dB |

**Quality Metrics:** the metrics are calculated from the mean squared error (MSE) between the original image $I$ and the compressed image $K$.

$$\mathrm{MSE} = \frac{1}{N}\sum_{i=1}^{N}(I_i-K_i)^2 \qquad \mathrm{PSNR} = 10\log_{10}\frac{255^2}{\mathrm{MSE}}$$

**Image Operations:** grayscale conversion, histogram and conversion to black and white with a threshold.

**Reproducible:** the input image is in the repository and the notebook shows every step and its result.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- METHODOLOGY -->
## Methodology

```mermaid
flowchart LR
    T[TIFF image] --> A[JPEG quality 80]
    T --> B[JPEG quality 10]
    A & B --> M[Size, SNR and PSNR]
    T --> G[Grayscale] --> H[Histogram]
    G --> W[Threshold at 128]
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **Data types matter:** squaring 8-bit pixels overflows, so the values must be converted to floating point first.
* **Compression has a cost:** quality 10 saves much more space, but loses about 6 dB.
* **Array shape shows the format:** a colour image has three channels and a grayscale image has one.
* **Numbers and eyes disagree:** quality 80 is almost 18 times smaller, and the difference is very hard to see.
* **Lossy means permanent:** what JPEG removes cannot be recovered, so the original must always be kept.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* Python 3.10 or later
* Jupyter Notebook

### Installation & Running Locally

1. Clone the repository
   ```bash
   git clone https://github.com/belarminooO/image-compression-fundamentals.git
   cd image-compression-fundamentals
   ```
2. Install the packages
   ```bash
   pip install notebook opencv-python numpy matplotlib
   ```
3. Open the notebook
   ```bash
   jupyter notebook Trabalho1.ipynb
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

Run the cells of `Trabalho1.ipynb` in order. Some cells open an image window: press any key to close it and continue.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate

<img src="https://skillicons.dev/icons?i=linkedin" width="20" alt="LinkedIn"/> [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/)

<img src="https://skillicons.dev/icons?i=gmail" width="20" alt="Email"/> [belarmino.s.bs@gmail.com](mailto:belarmino.s.bs@gmail.com)

Project Link: [https://github.com/belarminooO/image-compression-fundamentals](https://github.com/belarminooO/image-compression-fundamentals)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* Professor Gonçalo Valadão
* [OpenCV documentation](https://docs.opencv.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
