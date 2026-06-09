# Images and Vision (ISIS-4825)

Coursework, lab solutions, and lecture materials for **ISIS-4825 – Imágenes & Visión** at [Universidad de los Andes](https://uniandes.edu.co), semester **2026-10**.

This repository collects Jupyter notebooks, reference images, and lecture slides from a graduate course that covers classical image processing and deep learning for computer vision—from histogram operations and mathematical morphology to convolutional networks, object detection, and semantic segmentation.

## Course overview

ISIS-4825 introduces the foundations of image processing and deep learning as tools for solving real-world, multidisciplinary vision problems. The syllabus is organized into two major blocks:

| Block | Topics |
| --- | --- |
| **Image processing & analysis** | Image fundamentals, histogram processing, segmentation, edge detection, spatial filtering, mathematical morphology, feature extraction |
| **Machine learning & deep learning** | Neural networks, CNNs, transfer learning, object detection, semantic segmentation, transformers, and generative models |

Official course materials (assignments, datasets, and reference notebooks) are maintained in the [ISIS-4825 course repository](https://github.com/juanyepesp/ISIS-4825_202610_IMAGENES_Y_VISION).

## Repository structure

```
Images-and-Vision/
├── Classwork/          # Lab notebooks and shared test images
│   └── images/         # Sample images used across workshops (PAIDML set)
├── Slides/
│   ├── Generalidades/  # Syllabus and schedule
│   ├── Procesamiento y Análisis de Imágenes/   # Lectures 1–8
│   └── Machine Learning/                       # Lectures 9–14
├── pyproject.toml      # Python dependencies (classical image processing labs)
└── uv.lock
```

## Labs and notebooks

All workshop solutions live under `Classwork/`. Notebooks include analysis sections, visualizations, and discussion prompts aligned with each lab's learning objectives.

### Image processing (Talleres 1–6)

| Notebook | Topic |
| --- | --- |
| [`Scikit_image_Bootcamp.ipynb`](Classwork/Scikit_image_Bootcamp.ipynb) | Introduction to scikit-image: color models, histograms, thresholding |
| [`Taller 1.ipynb`](Classwork/Taller%201.ipynb) | Elementary image operations: histograms, arithmetic/logic ops, quantization, interpolation |
| [`Taller 2.ipynb`](Classwork/Taller%202.ipynb) | Histogram transformations: contrast stretching, equalization, thresholding |
| [`Taller 3.ipynb`](Classwork/Taller%203.ipynb) | Segmentation: thresholding, region growing, split-and-merge |
| [`Taller 4.ipynb`](Classwork/Taller%204.ipynb) | Contour detection with linear filters |
| [`Taller 5.ipynb`](Classwork/Taller%205.ipynb) | Linear and non-linear filters; convolution |
| [`Taller 6.ipynb`](Classwork/Taller%206.ipynb) | Mathematical morphology: erosion, dilation, opening, closing |

### Deep learning (Laboratorios 7–11)

| Notebook | Topic | Dataset / tools |
| --- | --- | --- |
| [`Taller 7.ipynb`](Classwork/Taller%207.ipynb) | ML fundamentals & feedforward neural networks | Pizza or not pizza? · TensorFlow / Keras |
| [`Taller 7 - Practica.ipynb`](Classwork/Taller%207%20-%20Practica.ipynb) | Practice companion for Lab 7 | Same as above |
| [`Taller 8.ipynb`](Classwork/Taller%208.ipynb) | Convolutional neural networks (CNNs) | Four Genre Movie Poster Images · TensorFlow / Keras |
| [`Taller 8 - Practica.ipynb`](Classwork/Taller%208%20-%20Practica.ipynb) | Practice companion for Lab 8 | Same as above |
| [`Taller 9.ipynb`](Classwork/Taller%209.ipynb) | CNNs with foundation models (transfer learning) | Fruits Dataset (Kaggle) · TensorFlow / Keras |
| [`Taller 10.ipynb`](Classwork/Taller%2010.ipynb) | Object detection with YOLO | Custom YOLO-format dataset (Kaggle) · Ultralytics |
| [`Taller 11.ipynb`](Classwork/Taller%2011.ipynb) | Semantic segmentation with U-Net | Oxford-IIIT Pet · TensorFlow / Keras |

Several deep-learning notebooks include **Open in Colab** badges that point to the official course repository for upstream assignment templates.

## Lecture slides

Slides are stored as PDFs under `Slides/` and mirror the weekly lecture sequence.

### Image processing (`Slides/Procesamiento y Análisis de Imágenes/`)

1. Introduction to image processing and ML  
2. Fundamentals and basic transformations  
3. Statistical representation and histogram processing  
4. Introduction to image segmentation  
5. Contour-based segmentation  
6. Spatial filtering  
7. Mathematical morphology  
8. Feature extraction  

### Machine learning (`Slides/Machine Learning/`)

9. ML and neural network fundamentals  
10. Training deep neural networks  
11. Convolutional neural networks  
12. Transfer learning, localization, and object detection  
13. Detection and segmentation — Transformers and ViT  
14. Generative models and trends  

Course schedule and full syllabus: [`Slides/Generalidades/`](Slides/Generalidades/).

## Getting started

### Prerequisites

- [Python 3.14+](https://www.python.org/) (see [`.python-version`](.python-version))
- [uv](https://docs.astral.sh/uv/) (recommended) or another virtual-environment manager
- [Jupyter](https://jupyter.org/) or VS Code / Cursor with a notebook kernel

### Install dependencies

The pinned environment in `pyproject.toml` covers **Talleres 1–6** and the scikit-image bootcamp:

```bash
git clone https://github.com/jsurrea/Images-and-Vision.git
cd Images-and-Vision
uv sync
```

Included libraries: NumPy, OpenCV, scikit-image, scikit-learn, Matplotlib, and ipykernel.

### Deep-learning labs (7–11)

Labs 7–11 were developed with **TensorFlow / Keras**, **Ultralytics (YOLO)**, and **Kaggle** datasets. Those packages are not listed in `pyproject.toml`; install them separately when running those notebooks locally, or use Google Colab via the badges in each notebook.

For Kaggle-backed labs, configure the [Kaggle API](https://www.kaggle.com/docs/api) (place `kaggle.json` in `~/.kaggle/` or set credentials as described in the notebook).

### Run a notebook

```bash
uv run jupyter notebook Classwork/
```

Or open any `.ipynb` file in your editor and select the project virtual environment as the kernel.

## Tech stack

| Area | Libraries |
| --- | --- |
| Classical image processing | scikit-image, OpenCV, NumPy, Matplotlib |
| Classical ML | scikit-learn |
| Deep learning | TensorFlow, Keras, Ultralytics |
| Data | Kaggle API, TensorFlow Datasets, pandas |

## Authorship

Solutions and notes in this repository were produced as **coursework for ISIS-4825** by a study group enrolled in the course.

## License

This project is released under the [MIT License](LICENSE).

## Related links

- **Course repository:** [juanyepesp/ISIS-4825_202610_IMAGENES_Y_VISION](https://github.com/juanyepesp/ISIS-4825_202610_IMAGENES_Y_VISION)
- **Universidad de los Andes — MINE program:** [Plan de estudios](https://sistemas.uniandes.edu.co/es/mineacademico/plan-estudios/enfasis-profundizacion)
