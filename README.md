# Armenian-Handwritten-Signs-Detection-and-Recognition
This project implements a deep learning system for Armenian handwritten character recognition using a CNN–BiLSTM hybrid architecture.
The model is trained on the Mashtots Armenian Handwritten Letters Dataset and is capable of detecting and recognizing handwritten Armenian characters from images.

The system includes:

- Dataset download using the Kaggle API

- Data preprocessing and augmentation

- A CNN–RNN hybrid neural network

- Model training and evaluation

- Confusion matrix and prediction visualization

- Character detection using OpenCV

- Character recognition from a new input image

Dataset

The model is trained using the Mashtots Armenian Handwritten Letters Dataset.

Dataset link: https://www.kaggle.com/datasets/metroyizheton/mashtots

The dataset contains:

- 78 classes

- 39 uppercase Armenian letters

- 39 lowercase Armenian letters

- thousands of handwritten samples

Model Architecture

The implemented model is a CNN–BiLSTM hybrid network.

Architecture:

- Input (64x64 grayscale image)

- Conv2D (32 filters)
MaxPooling

- Conv2D (64 filters)
MaxPooling

- Conv2D (128 filters)
MaxPooling

- Reshape

- Bidirectional LSTM (128 units)

- Dense Layer (Softmax, 78 classes)

Total parameters:

1,293,390
Installation

Clone the repository:

git clone https://github.com/YOUR_USERNAME/armenian-handwritten-recognition.git
cd armenian-handwritten-recognition

Install dependencies:

pip install tensorflow opencv-python imgaug scikit-learn seaborn kaggle
Kaggle Dataset Setup

You must have a Kaggle API key.

Place your Kaggle credentials in the environment variables:

os.environ['KAGGLE_USERNAME'] = 'YOUR_USERNAME'
os.environ['KAGGLE_KEY'] = 'YOUR_API_KEY'

Download dataset:

kaggle datasets download -d metroyizheton/mashtots
unzip mashtots.zip
Training the Model

Run the Python script:

python armenian_handwritten_signs_detection_and_recognition.py

The script will:

Download the dataset

Preprocess the images

Train the CNN–BiLSTM model

Evaluate the model

Generate visualizations

Results

The model achieves approximately:

Validation Accuracy ≈ 91%

The project also produces:

Training and validation loss curves

Training and validation accuracy curves

Confusion matrix

Example predictions

Character Detection

The project includes a character detection module using OpenCV.

Steps:

Convert image to grayscale

Apply adaptive thresholding

Detect contours

Extract character bounding boxes

Classify each detected character using the trained model

Example input image:

test.png

Example output:

Detected characters: ['36']
Example

Input handwritten character:

test.png

The model detects the character and predicts the corresponding Armenian class.

Project Structure
.
├── armenian_handwritten_signs_detection_and_recognition.py
├── test.png
├── README.md
Technologies Used

Python

TensorFlow / Keras

OpenCV

NumPy

Scikit-learn

Seaborn

Matplotlib

Kaggle API

Future Improvements

Possible extensions include:

Adding Grad-CAM interpretability

Improving character segmentation

Training with larger Armenian handwriting datasets

Real-time handwriting recognition

Deployment as a web application

Author

Margarita Petrosyan
