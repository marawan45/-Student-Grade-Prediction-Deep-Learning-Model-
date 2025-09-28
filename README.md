## Student Grade Prediction (Deep Learning Version)
A machine learning web application that predicts student grades based on their academic behavior and performance metrics using deep learning techniques.
# 🎯 Overview
This project implements a deep learning model to predict student grades (A, B, C, D, F) based on three key features:

Weekly Self Study Hours
Attendance Percentage
Class Participation Score

The application uses a neural network built with Keras/TensorFlow and provides an interactive web interface using Streamlit.
# 🚀 Features

Deep Learning Model: Neural network trained on student performance data
Interactive Web Interface: User-friendly Streamlit application
Real-time Predictions: Instant grade predictions based on input parameters
Data Preprocessing: Automatic feature scaling using StandardScaler
Grade Mapping: Clear visualization of numeric to letter grade conversion

# 📋 Requirements
streamlit
numpy
pandas
joblib
tensorflow
keras
# 🛠️ Installation

Clone the repository

bashgit clone <repository-url>
cd Grade_prediction(deep\ learning\ version)

Install dependencies

bashpip install -r requirements.txt

Ensure model files are present


student_performance_final_model.h5 (Trained Keras model)
scaler.pkl (Fitted StandardScaler)

# 🚀 Usage
Running the Jupyter Notebook

Open the notebook in Google Colab or Jupyter environment

bashjupyter notebook "Grade_prediction_(deeplearning_version).ipynb"

Install dependencies (if not already installed)

bash!pip install tensorflow keras sklearn imblearn pandas numpy matplotlib seaborn gradio

Run all cells to see the complete model development process:

Data loading and preprocessing
Model architecture design
Training with callbacks and regularization
Evaluation and visualization
Interactive Gradio interface




Open your browser and navigate to http://localhost:8501
Input student data:

Weekly Self Study Hours (0.0 - 40.0)
Attendance Percentage (50.0 - 100.0)
Class Participation (0.0 - 10.0)


Click "Predict Grade" to get the prediction

# 📊 Grade Mapping
Numeric ValueLetter Grade0A1B2C3D4F
🏗️ Model Architecture

Type: Deep Neural Network (Keras/TensorFlow)
Input Features: 3 (Weekly Study Hours, Attendance %, Class Participation)
Output: 5 classes (A, B, C, D, F grades)
Preprocessing: StandardScaler normalization
## app image
<img width="1139" height="645" alt="لقطة شاشة 2025-09-28 104628" src="https://github.com/user-attachments/assets/4ee21e72-0c18-4491-bf54-9539e5f64a33" />

# 📁 Project Structure
Grade_prediction(deep learning version)/
├── student_performance_final_model.h5  # Trained deep learning model
├── scaler.pkl                          # Fitted StandardScaler
├── Grade_prediction_(deeplearning_version).ipynb  # Complete model development notebook
├── README.md                           # Project documentation

🔧 Technical Details
Model Development Process
The complete model development process is documented in Grade_prediction_(deeplearning_version).ipynb, which includes:

Data Preprocessing:

Feature engineering and label encoding
Handling class imbalance with SMOTE
Standard scaling of features


Deep Learning Architecture:

Sequential neural network with multiple dense layers
Batch normalization and dropout for regularization
Softmax activation for multi-class classification


Model Training:

Adam optimizer with learning rate scheduling
Early stopping and model checkpointing
Class weight balancing


Model Evaluation:

Classification metrics and confusion matrix
Training/validation loss and accuracy curves
Performance analysis across grade classes



Data Preprocessing

Features are scaled using StandardScaler to normalize input ranges
Raw input values are automatically transformed before prediction

Model Input

Feature 1: Weekly Self Study Hours (continuous)
Feature 2: Attendance Percentage (continuous)
Feature 3: Class Participation Score (continuous)

Model Output

Predicted grade as numeric value (0-4)
Corresponding letter grade (A-F)

# 📈 Performance Considerations

Model automatically handles feature scaling
Predictions are generated in real-time
Input validation ensures data quality

# 🤝 Contributing

Fork the repository
Create a feature branch (git checkout -b feature/improvement)
Commit your changes (git commit -am 'Add new feature')
Push to the branch (git push origin feature/improvement)
Create a Pull Request

# 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
# 👨‍💻 Author
Marwan Eslam Oda
