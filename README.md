Dogs vs Cats Classification using CNN

Project Overview

This project uses a Convolutional Neural Network (CNN) to classify images into two categories: Cats and Dogs.

The model is trained using a dataset containing cat and dog images. Image augmentation techniques are used to improve model performance.

Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Jupyter Notebook

Project Features

- Image preprocessing
- Data augmentation
- CNN model implementation
- Model training and validation
- Accuracy and loss visualization
- Confusion matrix
- Classification report
- Trained model saved in Keras format

Dataset

The dataset contains cat and dog images divided into:

- Training data: 70%
- Testing data: 20%
- Additional testing data: 10%

Model Performance

- Training Accuracy: 75.35%
- Validation Accuracy: 80.53%
- Final Test Accuracy: 79.14%
- Final Test Loss: 0.4384

How to Run the Project

1. Install Python.
2. Install the required libraries:

pip install tensorflow numpy pandas matplotlib scikit-learn seaborn jupyter

3. Open the project folder in VS Code.
4. Open "DogVsCat Classifier.ipynb".
5. Select the Python kernel.
6. Run the notebook cells sequentially.

Model File

The trained model is saved as:

"dogs_vs_cats_cnn.keras"

Conclusion

The CNN model successfully classifies cat and dog images with approximately 79.14% test accuracy.