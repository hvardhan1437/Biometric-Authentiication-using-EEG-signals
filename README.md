## 🧠 Overview
This project implements an **EEG-based biometric authentication system** using advanced biomedical signal processing and deep learning.  
By leveraging the uniqueness of human brainwave patterns, this system provides a **secure, reliable, and non-invasive authentication method**.

---

## 📄 Abstract
The project explores EEG signals as a novel biometric modality for user authentication.  
A robust preprocessing pipeline was designed including:
- **Re-referencing (CAR)**
- **Butterworth Bandpass Filtering (1–50 Hz)**
- **Independent Component Analysis (ICA)**
- **Normalization (Z-score)**
- **Synchrosqueezing**
- **Principal Component Analysis (PCA)**

For classification, we employed:
- **Bi-LSTM (Bidirectional Long Short-Term Memory)**
- **LSTM Autoencoder**
- **Support Vector Machine (SVM)**
- **Random Forest (RF)**

The **Bi-LSTM model** achieved the highest accuracy, effectively capturing complex temporal dependencies in EEG signals.

---

## ⚙️ Project Workflow

<img width="625" height="410" alt="image" src="https://github.com/user-attachments/assets/19798d67-f6ce-407f-b7c5-341bdaafcb2d" />



---
### Preprocessing Pipeline
1. Re-referencing (Common Average Reference)
2. Butterworth bandpass filtering (1–50 Hz)
3. Independent Component Analysis (ICA)
4. Normalization (Z-score)
5. Synchrosqueezing for feature extraction
6. PCA for dimensionality reduction
---
## 🧪 Dataset
**EEG Motor Movement/Imagery Dataset** from **PhysioNet**  
- 109 subjects  
- 64-channel EEG  
- Motor/Imagery tasks  
- Sampling frequency: 160 Hz  
[PhysioNet Dataset Link](https://physionet.org/content/eegmmidb/1.0.0/)
<img width="327" height="271" alt="image" src="https://github.com/user-attachments/assets/24b20767-7d80-47ba-b220-3cbe4b855474" />


---
### Models Implemented
- **BiLSTM**: Captures bidirectional dependencies in EEG sequences.
- **LSTM Autoencoder**: Learns latent representations for authorized users.
- **SVM / Random Forest**: Baseline classifiers using extracted features.

---


## Results

### Snapshots of the signals sequentially

<img width="607" height="258" alt="image" src="https://github.com/user-attachments/assets/e23e5cb1-10f3-4800-85fc-4824164655fb" />

---

<img width="644" height="665" alt="image" src="https://github.com/user-attachments/assets/85acfbff-6a69-44b5-8305-61794e1e8bb2" />

---

<img width="579" height="245" alt="image" src="https://github.com/user-attachments/assets/6e0a6607-7c1a-4087-8e95-1c33e3f3e856" />

---


<img width="607" height="258" alt="image" src="https://github.com/user-attachments/assets/4b3f1a30-1b5b-41cc-9fd4-e59e23cca69c" />

---

<img width="697" height="252" alt="image" src="https://github.com/user-attachments/assets/c8bed4e0-a07d-4f7d-9a91-b8feee236c63" />

---

<img width="697" height="234" alt="image" src="https://github.com/user-attachments/assets/4494ddb8-9dfd-46ac-894f-82d358c954f7" />

---

<img width="690" height="251" alt="image" src="https://github.com/user-attachments/assets/152c0a93-9c71-4c7d-bd90-14da41d0a5a6" />

---
<img width="678" height="259" alt="image" src="https://github.com/user-attachments/assets/346279bf-15d2-40a4-bf3c-084456d31ba6" />

---
<img width="531" height="338" alt="image" src="https://github.com/user-attachments/assets/92d49dbd-98af-4762-9245-583aa020035f" />

---
<img width="391" height="69" alt="image" src="https://github.com/user-attachments/assets/35b168f9-d7cf-4348-bff9-a6aa3267e45b" />

---
<img width="511" height="355" alt="image" src="https://github.com/user-attachments/assets/706fb11e-f328-41c4-b4f8-9907404153c5" />

---
<img width="362" height="212" alt="image" src="https://github.com/user-attachments/assets/1d5f38dc-40e7-4d26-9da1-90ae99fba699" />

---
# Model Results

### Support Vector Machine

<img width="774" height="287" alt="image" src="https://github.com/user-attachments/assets/4db514c2-5f95-41b6-92d7-58f2837595ef" />

---
<img width="577" height="551" alt="image" src="https://github.com/user-attachments/assets/cd0adbd3-473e-422d-8bec-9012f5c85964" />

---
<img width="1258" height="462" alt="image" src="https://github.com/user-attachments/assets/51488adb-a760-40df-b514-76e21028d5e0" />

---

### Bi-LSTM

<img width="1084" height="436" alt="image" src="https://github.com/user-attachments/assets/0fd5d3c2-d067-4db6-a1de-5f9a0cf78c93" />

---
<img width="1065" height="184" alt="image" src="https://github.com/user-attachments/assets/26380ed6-e293-4ff9-8fe9-8f4fceb1bfbb" />

---
<img width="488" height="490" alt="image" src="https://github.com/user-attachments/assets/f62a1503-8d38-4bbe-a87d-bb6944504807" />

---

### LSTM-Autoencoder

<img width="609" height="601" alt="image" src="https://github.com/user-attachments/assets/26519aae-48b0-4762-9a7f-64fbfd69447e" />

---
<img width="860" height="335" alt="image" src="https://github.com/user-attachments/assets/7b5c041a-4bfd-4da3-81df-26ce02b9f8c0" />

---



## 🧩 Technologies Used
- Python  
- MNE-Python  
- NumPy, SciPy, Matplotlib  
- TensorFlow / Keras  
- Scikit-learn  

---

👨‍💻 Authors

A. Venkata Satya

K. N. Lakshmi

K. Hemavardhan Reddy

K. V. Vamshidhar Reddy

Under the guidance of: Dr. Amrutha Veluppal

Amrita School of Artificial Intelligence, Amrita Vishwa Vidyapeetham
