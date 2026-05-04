# DL-mini-project

This is my Deep Learning Mini Project repository

This project is based on Human Activity Recognition (HAR) using deep learning techniques. 
The main aim of the project is to classify different human activities such as walking, sitting, and running using sensor-based data. 
This system is useful in applications like healthcare, fitness tracking, and smart devices.

The dataset used in this project is in CSV format and contains around 2947 records with 561 features. The target variable is “Activity,” which represents different types of human actions. This problem is a multi-class classification task.

Before training the models, data preprocessing is performed. Label Encoding and One-hot Encoding are applied to convert categorical data into numerical form.
Feature scaling is done using StandardScaler to normalize the data. The dataset is then divided into training and testing sets.

In this project, three deep learning models are used: ANN, CNN, and LSTM. ANN acts as a baseline model, CNN helps in extracting important features, 
and LSTM captures sequential patterns in the data.

The performance of all models is compared using accuracy. CNN and LSTM performed better than ANN. 
The results are shown using graphs and bar charts to visualize the comparison.

In conclusion, deep learning models can effectively classify human activities with good accuracy. 
This project demonstrates the practical use of deep learning in real-world applications such as healthcare and fitness systems.

Future improvements include using larger datasets, applying advanced models like GRU or RNN, and deploying the system as a real-time application.
