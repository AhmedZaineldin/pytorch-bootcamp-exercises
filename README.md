# 🔥 PyTorch Deep Learning Bootcamp: Exercise Solutions

My solutions to the exercises from the Udemy course **[PyTorch for Deep Learning Bootcamp](https://www.udemy.com/course/pytorch-for-deep-learning/)** by Daniel Bourke (Zero To Mastery).

The exercises go from basic tensor operations up to replicating a research paper (Vision Transformer) and deploying a model with Gradio. Every notebook here is filled in and has been run, so you can see the outputs.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## 📚 Contents

| # | Notebook | Topics covered |
|---|----------|----------------|
| 00 | [PyTorch Fundamentals](00_pytorch_exercises.ipynb) | Tensors, shapes, matrix multiplication, random seeds, GPU (CUDA) usage |
| 01 | [PyTorch Workflow](01_pytorch_workflow_exercises.ipynb) | Building a linear regression model, training/testing loops, saving and loading models |
| 02 | [Neural Network Classification](02_pytorch_classification_exercises.ipynb) | Binary and multi-class classification (`make_moons`, spiral data), non-linear activations, writing Tanh by hand, `torchmetrics` |
| 03 | [Computer Vision](03_pytorch_computer_vision_exercises.ipynb) | MNIST / FashionMNIST, CNNs, the TinyVGG architecture, confusion matrices |
| 04 | [Custom Datasets](04_pytorch_custom_datasets_exercises.ipynb) | Loading your own image data (pizza / steak / sushi from Food101), custom `Dataset` classes, data augmentation |
| 05 | [Going Modular](05_pytorch_going_modular_exercise_template.ipynb) | Turning notebook code into reusable Python scripts (`data_setup.py`, `engine.py`, `train.py`, ...) |
| 06 | [Transfer Learning](06_pytorch_transfer_learning_exercises.ipynb) | Fine-tuning pretrained EfficientNet models from `torchvision`, making predictions on custom images |
| 07 | [Experiment Tracking](07_pytorch_experiment_tracking_exercise_template.ipynb) | Tracking and comparing several modelling experiments with TensorBoard (`SummaryWriter`) |
| 08 | [Paper Replicating](08_pytorch_paper_replicating_exercises.ipynb) | Building a Vision Transformer (ViT) from the original paper, compared with the pretrained `vit_b_16` |
| 09 | [Model Deployment](09_pytorch_model_deployment_exercises.ipynb) | Comparing EfficientNet vs ViT on speed and accuracy, building a Gradio demo for the FoodVision model |

---

## 🤗 Live demos

I deployed models from this course (and one follow-up project) as Gradio apps on Hugging Face Spaces. Try them in your browser:

| Demo | What it does | Link |
|------|--------------|------|
| 🍕 **FoodSnap** (FoodVision Mini) | Tells you whether a food photo shows pizza, steak or sushi | [Open Space](https://huggingface.co/spaces/AhmedZaineldin/FoodVisionMini) |
| 🍔 **FoodVision Big** | Sorts food photos into all 101 Food101 dishes | [Open Space](https://huggingface.co/spaces/AhmedZaineldin/FoodSnapV2) |
| 🌸 **Flowers102 Hybrid Classifier** | Names the flower species in a photo (Oxford Flowers102) | [Open Space](https://huggingface.co/spaces/AhmedZaineldin/flowers102-hybrid-classifier) |

👉 All my Spaces are on my [Hugging Face profile](https://huggingface.co/AhmedZaineldin).

---

## 🚀 Getting started

### Option 1: Google Colab (easiest)
Open any notebook on GitHub and click **"Open in Colab"**, or upload it at [colab.research.google.com](https://colab.research.google.com). Switch the runtime to GPU via **Runtime → Change runtime type → GPU**.

### Option 2: Run locally
```bash
git clone https://github.com/AhmedZaineldin/pytorch-deep-learning-bootcamp.git
cd pytorch-deep-learning-bootcamp

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install torch torchvision torchmetrics matplotlib pandas scikit-learn mlxtend tensorboard gradio jupyter
jupyter notebook
```

> For GPU support, install the PyTorch build that matches your CUDA version from [pytorch.org](https://pytorch.org/get-started/locally/).

---

## 🛠️ Tech stack

- **PyTorch** and **torchvision**: models, datasets, transforms, pretrained weights
- **torchmetrics**: accuracy and other evaluation metrics
- **scikit-learn**: toy datasets and train/test splits
- **matplotlib**, **mlxtend**: plots and confusion matrices
- **TensorBoard**: experiment tracking
- **Gradio**: model demo for deployment

---

## 🎯 What I learned

- How the PyTorch workflow fits together: data → model → loss/optimizer → training loop → evaluation → save/load
- Writing training and testing loops myself and using GPUs
- Building CNNs from scratch, then using transfer learning to get much better results with less data
- Organizing deep learning code into reusable modules
- Tracking experiments so different models can be compared fairly
- Reading a research paper and turning its equations and figures into working code (ViT)
- Weighing the trade-offs (accuracy, size, speed) when deploying a model

---

## 👤 Author

**Ahmed Zaineldin**
- GitHub: [@AhmedZaineldin](https://github.com/AhmedZaineldin)
- Hugging Face: [AhmedZaineldin](https://huggingface.co/AhmedZaineldin)

---

## 🙏 Acknowledgements

- Course: [PyTorch for Deep Learning Bootcamp](https://www.udemy.com/course/pytorch-for-deep-learning/) by **Daniel Bourke** / **Zero To Mastery**
- Official course materials: [mrdbourke/pytorch-deep-learning](https://github.com/mrdbourke/pytorch-deep-learning)
- Exercise templates come from the course. The solutions are my own work.

---

## 📄 License

This repo is for learning only. The exercise templates belong to the original course author. Feel free to use my solutions as a reference, but you'll learn more by trying the exercises yourself first. 🙂
