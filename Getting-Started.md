Welcome to the ibm-skills-ai-colab-sessions wiki!

> **Purpose**: To support the architectural and technical requirements for running [*Jupyter Notebooks*]() locally and remotely, with the view define, stand up and execute Machine Learning models and define areas of constraints/limitations for such.

### Quick Start

To run these repository notebooks, with zero configuration, go to [Quick Start](https://github.com/iPoetDev/ibm-skills-ai-colab-sessions/wiki/Quick-Start)

## Remote Compute

The preferred remote compute platform is Google Research's Colaboratory: <sub>[![GoogleColab](https://img.shields.io/badge/Google-CoLab-0e80c1?logo=googlecolab&logoColor=d39816)](https://colab.research.google.com/ "Google Research: CoLab: Free Compute Credits across CPU/GPU")</sub>.

## Local Compute

### SciKit-Learn

Here's a concise list of the minimum and optimum hardware requirements to run scikit-learn using Jupyter Notebook on Mac, Linux, and Windows:

Minimum Requirements (all platforms):
- CPU: 1 GHz dual-core processor
- RAM: 4 GB
- Storage: 5 GB free space
- Python 3.8 or higher

Optimum Requirements (all platforms) <sup>1, 2, 3</sup>:
- CPU: 2.5 GHz quad-core processor or better
- RAM: 16 GB or more
- Storage: 20 GB or more SSD
- Python 3.8 or higher

Notes:
- <sup>1</sup> These requirements are general guidelines and may vary depending on the size and complexity of your datasets and models.
- <sup>2</sup> For large datasets or complex models, more RAM and a faster CPU will significantly improve performance.
- <sup>3</sup> GPU acceleration is not natively supported by scikit-learn, so a dedicated GPU is not necessary unless you're using other libraries that can utilize it.


---

### HuggingFace's Accelerate, Transfomers

A concise list of the minimum and optimum hardware requirements to run Hugging Face Accelerate and Transformers:

Minimum Requirements:
- CPU: 2 GHz quad-core processor
- RAM: 8 GB
- Storage: 10 GB free space
- Python 3.7 or higher

Optimum Requirements:
- CPU: 3.5 GHz octa-core processor or better
- RAM: 32 GB or more
- GPU: NVIDIA GPU with at least 8 GB VRAM (e.g., RTX 2070 or better)
- Storage: 50 GB or more SSD
- Python 3.7 or higher

Notes:
- <sup>4</sup> These requirements can vary significantly depending on the size and complexity of the models you're working with.
- <sup>5</sup> For large language models (e.g., GPT-3, T5-large), more RAM and GPU memory are crucial.
- <sup>6</sup> While it's possible to run Transformers on CPU, a CUDA-capable NVIDIA GPU is highly recommended for reasonable performance, especially for training.
- <sup>7</sup>The Accelerate library is designed to help run models on various hardware setups, including multi-GPU and TPU configurations.


