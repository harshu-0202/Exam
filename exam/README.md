# Deep Learning & Computer Vision – Exam Set C

## 📌 Project Overview

This project demonstrates practical implementations of Artificial Intelligence, Machine Learning, Deep Learning, Computer Vision, Natural Language Processing (NLP), and Time-Series Forecasting using Python.

The project is divided into multiple steps, covering data preprocessing, model building, training, evaluation, visualization, and saving trained models.

## 🎯 Objectives

- Understand Artificial Neural Networks (ANN).
- Perform image processing using OpenCV.
- Detect human faces using Haar Cascade.
- Build and compare CNN and ANN models.
- Perform temperature forecasting using GRU.
- Explore Transformer models for NLP tasks.
- Evaluate models using appropriate performance metrics.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| OpenCV | Image processing |
| Scikit-learn | Machine learning |
| TensorFlow / Keras | Deep learning |
| Hugging Face Transformers | NLP models |
| Jupyter Notebook | Development environment |

## 📂 Project Structure

```text
Exam_Set_C/
│
├── Exam_Set_c.ipynb
├── README.md
│
├── outputs/
│   ├── Image processing results
│   ├── Face detection images
│   └── Visualization plots
│
├── cnn_mnist_model.h5
└── rnn_temperature_model.h5
```

## 📚 Project Modules

### 1. Artificial Neural Network (ANN)
- Dataset: Wine Dataset
- Classification using ANN
- Model training and evaluation
- Accuracy calculation

### 2. Computer Vision using OpenCV
- Image loading and resizing
- HSV color conversion
- Color masking
- Morphological operations
- Sobel edge detection
- Face detection using Haar Cascade

### 3. CNN vs ANN on MNIST
- MNIST handwritten digit dataset
- CNN model implementation
- ANN baseline model
- Model training and comparison
- Confusion matrix
- Classification report
- Feature map visualization

### 4. RNN (GRU) Temperature Forecasting
- Daily temperature dataset
- Data preprocessing
- Time-series sequence creation
- GRU model implementation
- Naive baseline comparison
- RMSE and MAE evaluation

### 5. Transformers and NLP
- Fill-mask prediction using DistilBERT
- Text generation using DistilGPT-2
- Temperature-based text generation
- Natural Language Processing experiments

### 6. Summary and Reflection
- Comparison of ANN, CNN, GRU, and Transformer approaches
- Model performance summary
- Results and observations

## 📊 Datasets Used

1. Wine Dataset – Scikit-learn
2. Sample Images – Scikit-image
3. MNIST Dataset – TensorFlow/Keras
4. Daily Minimum Temperatures Dataset
5. Sample text prompts – NLP experiments

## ⚙️ Installation

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn
pip install opencv-python scikit-learn
pip install tensorflow transformers torch
pip install jupyter
```

## ▶️ How to Run

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Open the project folder.

```bash
cd Exam_Set_C
```

**Step 3:** Launch Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Exam_Set_c.ipynb`.

**Step 5:** Run all cells sequentially.

## 💾 Output Models

The notebook saves the trained models:

- `cnn_mnist_model.h5`
- `rnn_temperature_model.h5`

The image processing module also saves generated images in the `outputs/` folder.

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)

## 🎓 Learning Outcomes

After completing this project, you will understand:

- How neural networks work.
- How to process and analyze images.
- How CNNs recognize handwritten digits.
- How GRU networks forecast time-series data.
- How Transformer models perform NLP tasks.
- How to evaluate and compare deep learning models.

## 👨‍💻 Author

**Prajapati Harshil**

## 📄 License

This project is created for educational and academic purposes.
