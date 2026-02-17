# Classification Image Simpsons

Proyek ini merupakan implementasi Deep Learning untuk klasifikasi gambar karakter The Simpsons menggunakan Convolutional Neural Network (CNN) dengan TensorFlow/Keras.

## Deskripsi Proyek

Model ini dapat mengklasifikasikan gambar karakter The Simpsons ke dalam 5 kelas berbeda. Proyek ini dibangun menggunakan CNN dari scratch dengan arsitektur custom yang dioptimalkan untuk task klasifikasi gambar.

## Dataset

- **Total Data**: 12,242 gambar
- **Jumlah Kelas**: 5 karakter Simpsons
- **Split Data**:
  - Training: 9,793 gambar (80%)
  - Validation: 1,224 gambar (10%)
  - Test: 1,225 gambar (10%)
- **Ukuran Gambar**: Beragam (di-resize menjadi 224 x 224 pixels saat preprocessing)


## Arsitektur Model

Model menggunakan arsitektur CNN Sequential dengan struktur sebagai berikut:

```
Layer                           Output Shape              Parameters
=============================================================================
Conv2D (32 filters, 3x3)        (None, 222, 222, 32)      896
MaxPooling2D (2x2)              (None, 111, 111, 32)      0
Conv2D (64 filters, 3x3)        (None, 109, 109, 64)      18,496
MaxPooling2D (2x2)              (None, 54, 54, 64)        0
Conv2D (128 filters, 3x3)       (None, 52, 52, 128)       73,856
MaxPooling2D (2x2)              (None, 26, 26, 128)       0
Flatten                         (None, 86528)             0
Dense (512 units, ReLU)         (None, 512)               44,302,848
Dropout (0.5)                   (None, 512)               0
Dense (5 units, Softmax)        (None, 5)                 2,565
=============================================================================
Total Parameters: 44,398,661 (169.37 MB)
Trainable Parameters: 44,398,661 (169.37 MB)
Non-trainable Parameters: 0 (0.00 B)
```

## Teknologi yang Digunakan

- **Python 3.x**
- **TensorFlow 2.x**
- **Keras**
- **TensorFlow.js**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **scikit-learn**

## Fitur

### Data Augmentation
Model menggunakan berbagai teknik augmentasi data untuk meningkatkan generalisasi:
- Rotation (±20°)
- Zoom (±20%)
- Shear transformation (±20%)
- Horizontal flip
- Width shift (±20%)
- Height shift (±20%)
- Rescaling (1/255)

### Training Configuration
- **Optimizer**: Adam
- **Loss Function**: Categorical Crossentropy
- **Metrics**: Accuracy
- **Batch Size**: 32
- **Max Epochs**: 30
- **Target Accuracy**: 95% (training & validation)

### Callbacks
1. **Custom Early Stopping**: Menghentikan training ketika accuracy ≥ 95%
2. **ModelCheckpoint**: Menyimpan best model berdasarkan validation loss
3. **ReduceLROnPlateau**: Mengurangi learning rate ketika tidak ada improvement (patience=3, factor=0.2)

## Cara Menjalankan Proyek

### 1. Clone Repository
```bash
git clone https://github.com/MIAbidin/Simpsons-Characters-Classification-Image.git
cd Simpsons-Characters-Classification-Image
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Jalankan Training
Buka dan jalankan melalui **Jupyter Notebook** atau **Google Colab**:
```
notebook.ipynb
```

**Jika menggunakan Google Colab:**
```python
# Mount Google Drive untuk menyimpan model
from google.colab import drive
drive.mount('/content/drive')

# Jalankan semua cell di notebook
# Model akan tersimpan sebagai 'best_model.keras'
```
