# Masked vs Unmasked Face Detection

A deep learning project that classifies whether a person is wearing a face mask or not using **Convolutional Neural Networks (CNN)** and **MobileNetV2 Transfer Learning**. The notebook also includes image prediction and real-time webcam detection.

## Features

- Image preprocessing
- Custom CNN model
- MobileNetV2 transfer learning
- Model training and evaluation
- Prediction on test and external images
- Real-time webcam face mask detection

## Technologies Used

- Python
- TensorFlow & Keras
- OpenCV
- NumPy
- Matplotlib
- Google Colab

## Dataset

The project uses a **Masked and Unmasked Face Dataset** containing two classes:
- Masked
- Unmasked

## Project Structure

```
├── CODE__1003___1015___1039.ipynb
├── README.md
└── dataset/
```

## How to Run

1. Clone the repository.
2. Install the required libraries:
   ```bash
   pip install tensorflow opencv-python matplotlib numpy
   ```
3. Open the notebook in **Google Colab** or **Jupyter Notebook**.
4. Update the dataset path if needed and run all cells.

## Results

The **MobileNetV2** model achieved better accuracy and generalization than the custom CNN. The project successfully classifies masked and unmasked faces from images and webcam input.

## Author

**Anika Tahasin**  
Department of Computer Science and Engineering  
Premier University
