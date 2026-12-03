# ✍️ Text Generation using Neural Network

A sequence-to-sequence Natural Language Processing (NLP) project that trains a Long Short-Term Memory (**LSTM**) neural network using **TensorFlow/Keras** to predict the next word and auto-complete sentences.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Model Architecture](#model-architecture)
- [Dataset & Preprocessing](#dataset--preprocessing)
- [Tech Stack](#tech-stack)
- [Installation & Setup](#installation--setup)
- [Running the Project](#running-the-project)

---

## 📌 Overview
**Text Generation using Neural Network** processes a domain-specific text corpus covering Artificial Intelligence and Machine Learning concepts, converts sentences into n-gram sequences, and trains a deep recurrent neural network to generate coherent multi-word continuations from an initial seed word.

---

## 🧠 Model Architecture
The model is implemented using the Keras Sequential API with the following layers:

| Layer | Type | Configuration |
| :--- | :--- | :--- |
| **1. Embedding** | `keras.layers.Embedding` | `input_dim=134`, `output_dim=80` |
| **2. Recurrent** | `keras.layers.LSTM` | `150` units, `activation="relu"` |
| **3. Output** | `keras.layers.Dense` | `134` units, `activation="softmax"` |

* **Optimizer:** `Adam`
* **Loss Function:** `categorical_crossentropy`
* **Training Duration:** 100 epochs

---

## 📊 Dataset & Preprocessing
* **Corpus:** Curated text dataset covering Artificial Intelligence, Machine Learning, Deep Learning, and NLP.
* **Tokenization:** Word-level tokenization using `tensorflow.keras.preprocessing.text.Tokenizer` (vocabulary size: 134 classes).
* **Sequence Generation:** Line-by-line n-gram sequence splitting with pre-padding (`pad_sequences(..., padding="pre")`) to standardize input sequence lengths.
* **Target Encoding:** One-hot encoding via `to_categorical`.

---

## 🛠️ Tech Stack
* **Language:** Python 3
* **Deep Learning:** TensorFlow / Keras
* **Numerical Computing:** NumPy
* **Data Visualization:** Matplotlib

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com<your-username>/text-generation-using-neural-network.git
   cd text-generation-using-neural-network
   ```

2. **Install dependencies**
   ```bash
   pip install tensorflow numpy matplotlib
   ```

---

## 🚀 Running the Project
1. Open `text generation.ipynb` (or run `text_generation.py`) in Google Colab or a local Python environment.
2. Run all cells sequentially to preprocess the text, train the LSTM model for 100 epochs, visualize training metrics, and generate text continuations from a seed word.
