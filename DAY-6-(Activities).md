# Motion Classification Using M5Stack and IMU Data

## Overview

This project focuses on collecting motion data using an M5Stack device and classifying different types of movements using a machine learning classification model. The goal is to recognize five distinct motion patterns based on IMU sensor data.

The five target motions are:

* Horizontal roll
* Vertical roll
* Stop (no movement)
* Back and forth motion
* Up and down motion

---

## Data Collection with M5Stack

The M5Stack device is equipped with an IMU sensor that provides acceleration and angular velocity data along three axes. During data collection, the device is held or attached to an object and moved according to each predefined motion pattern.

For each motion type, data are recorded at a fixed sampling rate to ensure consistency. The raw data include acceleration and gyroscope values on the x, y, and z axes. These signals naturally contain noise and small fluctuations caused by hand movement and sensor limitations.

---

## Data Preprocessing

Before classification, the raw IMU data are preprocessed to improve data quality. This includes applying smoothing or filtering techniques such as moving average or low-pass filtering to reduce noise.

The data are then segmented into fixed-size time windows. This step allows the system to capture temporal characteristics of each motion and prepares the data for feature extraction.

---

## Feature Extraction

Feature extraction is performed to transform time-series IMU data into meaningful numerical representations. Common features include statistical measures such as mean, standard deviation, maximum, minimum, and root mean square (RMS) values for each axis.

These features help distinguish between different motion patterns by summarizing the intensity and direction of movement over time.

---

## Classification Model

A supervised classification model is used to identify the motion type based on the extracted features. The dataset is labeled according to the five motion categories and split into training and testing sets.

Various classification algorithms can be applied, such as logistic regression, support vector machines, or random forest classifiers. The model learns the relationship between motion features and motion labels during training.

---

## Evaluation and Results

The performance of the classification model is evaluated using standard metrics such as accuracy, precision, recall, and confusion matrices. These metrics help assess how well the model distinguishes between similar motion patterns, such as horizontal and vertical movements.

The results demonstrate that IMU-based motion classification using M5Stack is effective for recognizing basic motion types when proper preprocessing and feature extraction are applied.

---

## Conclusion

This project shows that M5Stack and IMU sensors can be effectively used to collect motion data and classify different types of movements. By combining sensor data processing with machine learning classification techniques, the system can accurately recognize motion patterns in real time or offline analysis.

This approach can be extended to applications such as gesture recognition, activity monitoring, and human–machine interaction!


<img width="640" height="480" alt="accuracy" src="https://github.com/user-attachments/assets/82984ec6-4cfe-4413-88c7-2b2be58ca6d5" />
<img width="500" height="500" alt="confusion_Centroid" src="https://github.com/user-attachments/assets/01713bda-0cab-4e61-a0d3-4fa76a0524c9" />
<img width="600" height="600" alt="pca" src="https://github.com/user-attachments/assets/4602091b-2e2f-441e-9316-d7b34363828e" />

