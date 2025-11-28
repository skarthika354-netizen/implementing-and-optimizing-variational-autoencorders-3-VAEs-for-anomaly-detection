# implementing-and-optimizing-variational-autoencorders-3-VAEs-for-anomaly-detection
# CREDIT CARD FRAUD DETECTION USING VARIATIONAL AUTOENCODER (VAE)

## Comprehensive Project Report

---

## 1. Introduction

Digital payment systems have rapidly expanded, increasing the number of online transactions worldwide. This growth has also increased the risk of fraudulent activities. Traditional supervised learning models struggle with extremely imbalanced datasets where fraudulent transactions constitute less than one percent of all records. To address this challenge, anomaly detection models based on deep learning are widely used.

This project presents a Variational Autoencoder (VAE) model for credit card fraud detection. The approach treats fraud cases as anomalies. The model is trained only on normal transactions, enabling it to learn normal behavioral patterns and identify deviations as potential fraud.

---

## 2. Problem Definition

The primary challenge in credit card fraud detection is the severe imbalance between normal and fraudulent transactions. Training a standard classifier leads to poor fraud detection performance. Therefore, an unsupervised anomaly detection method is required.

This project implements a Variational Autoencoder to model the distribution of normal transactions. During testing, reconstruction errors are computed. Higher error values indicate unusual transactions, allowing the detection of fraud.

---

## 3. Objectives

1. To analyze and preprocess the credit card fraud dataset.
2. To design an efficient VAE architecture for anomaly detection.
3. To train the VAE using only normal samples.
4. To detect anomalies using reconstruction error thresholds.
5. To evaluate the model using ROC AUC, confusion matrix, and classification metrics.

---

## 4. Dataset Description

The dataset contains real credit card transactions made by European cardholders. It includes:

* 284807 total transactions
* 492 fraudulent transactions (0.172 percent)

Features consist of:

* V1 to V28 PCA components (anonymized numerical features)
* Amount
* Time
* Class label: 0 for normal, 1 for fraud

Only Class 0 data is used for training the VAE.

---

## 5. Methodology

### 5.1 Data Preprocessing

* Load the dataset and inspect missing values.
* Apply feature scaling using standard normalization.
* Separate normal and fraudulent data.
* Split data into training and testing sets.
* Use normal transactions exclusively for training.

### 5.2 VAE Architecture

The VAE consists of three components:
**Encoder:** Compresses input into a latent space defined by mean and variance.
**Reparameterization:** Samples latent variables using learned distributions.
**Decoder:** Reconstructs input data from latent variables.

The loss function combines reconstruction loss with KL divergence, enforcing smooth latent distribution learning.

### 5.3 Training Process

The model was trained for 80 epochs. Since VAEs are probabilistic, slight variations in loss values are expected. The training loss stayed between 0.999 and 1.001, showing stable and successful learning of normal patterns.

### 5.4 Anomaly Detection

During testing:

* Reconstruction error is calculated for each transaction.
* A threshold is determined based on reconstruction error distribution.
* Values above the threshold are classified as fraud.

---

## 6. Experimental Results

### 6.1 Training Loss

The loss trend remained stable, indicating that the model effectively captured normal transaction behavior.

### 6.2 ROC AUC Score

The ROC AUC obtained is 0.9583962594604527. This reflects strong separation between fraudulent and normal transactions.

### 6.3 Confusion Matrix Analysis

* True normal predictions: 54102
* Normal misclassified as fraud: 2762
* Fraud misclassified as normal: 11
* Correct fraud predictions: 87

### 6.4 Classification Report Summary

* Normal class: high precision and recall
* Fraud class: low precision but high recall (0.89)

High recall for fraud detection ensures the model captures the majority of fraudulent cases.

### 6.5 Accuracy

The overall model accuracy is 95 percent, validating good general performance. However, recall and ROC AUC are more meaningful in imbalanced datasets.

---

## 7. Discussion

The VAE performs effectively as an anomaly detection model. Although some normal transactions are flagged as fraud, this trade-off is acceptable. The model prioritizes detecting fraud even at the cost of false positives. The high ROC AUC score demonstrates strong model reliability.

The reconstruction-based approach proves successful, especially in environments where fraudulent labels are scarce.

---

## 8. Advantages of VAE in Fraud Detection

* Excellent performance on imbalanced datasets.
* No need for labeled fraud samples during training.
* Learns complex hidden patterns automatically.
* Produces a continuous latent representation, improving generalization.

---

## 9. Limitations

* Produces false positives due to sensitivity in reconstruction.
* Threshold selection is critical.
* Training requires computational resources.

---

## 10. Applications

* Online banking fraud detection
* Insurance claim anomaly detection
* Intrusion detection in networks
* Industrial defect detection

---

## 11. Conclusion

The project successfully demonstrates the effectiveness of a Variational Autoencoder in detecting fraudulent transactions in a highly imbalanced dataset. The model achieved excellent ROC AUC results and high recall for fraudulent classes. These results confirm that VAEs are powerful tools for anomaly detection tasks. Further enhancements can improve accuracy and reduce false positives.

---

## 12. Future Enhancements

* Use adaptive, dynamic thresholding techniques.
* Implement hybrid models combining VAE with supervised classifiers.
* Explore deeper architectures such as Conditional VAE.
* Deploy model as a real-time fraud detection system.

---

## 13. References

References include VAE research papers, anomaly detection literature, and the credit card fraud dataset documentation.
