# DAY 5

## Questions

### 1. Process of collecting raw IMU data

Raw IMU data are obtained directly from inertial sensors such as accelerometers and gyroscopes. The sensor is placed on the object or body being measured and configured with a fixed sampling rate. During data collection, the IMU records acceleration and angular velocity values along each axis over time. At this stage, the data include noise, sensor bias, and small measurement errors.

---

### 2. Why perform smoothing and filtering of raw IMU data

Raw IMU signals are usually noisy due to sensor limitations, vibration, and environmental disturbances. Smoothing and filtering are applied to reduce this noise and remove unwanted high-frequency components. This helps preserve the true motion patterns while improving the stability and reliability of the data, which is essential for accurate analysis and modeling.

---

### 3. What is performed in feature extraction

Feature extraction involves transforming raw or filtered IMU signals into meaningful numerical descriptors. Common features include statistical values such as mean, variance, and root mean square, as well as frequency-based features obtained using Fourier analysis. These features summarize the motion data and make it easier for regression models to learn useful patterns.

---

### 4. Comment on the analysis performed: use and need

The analysis is performed to understand the relationship between IMU measurements and the target variable being predicted. It allows us to evaluate motion behavior, quantify performance, and build predictive models. Without proper analysis, raw sensor data alone provide limited practical insight.

---

### 5. Process of collecting smooth IMU data

Smooth IMU data are obtained by applying filtering or smoothing techniques to the raw sensor signals after collection. Methods such as moving average or low-pass filters are commonly used. The resulting data are more stable and better suited for feature extraction and regression analysis.

---

### 6. What is R² metric

The R² metric, also known as the coefficient of determination, measures how well a regression model explains the variance in the observed data. A higher R² value indicates that the model predictions closely match the actual values, while a lower value suggests weaker predictive performance.

---

### 7. Description of different regression algorithms

Different regression algorithms are used to model relationships between input features and outputs. Linear regression assumes a linear relationship, while Ridge and Lasso regression add regularization to reduce overfitting. More advanced methods, such as support vector regression and random forest regression, can capture nonlinear patterns in IMU data.

---

### 8. Comparison of the performance of different regression algorithms

The performance of regression algorithms varies depending on the characteristics of the data. Linear models perform well for simple relationships, whereas nonlinear models often achieve better results when the data are complex or noisy. Performance is typically compared using metrics such as R² and error measurements.

---

### 9. Which algorithm works best

There is no single algorithm that works best in all cases. The optimal choice depends on the data quality, feature set, and problem complexity. Therefore, multiple regression models should be tested and compared experimentally to determine the most suitable one.

---


