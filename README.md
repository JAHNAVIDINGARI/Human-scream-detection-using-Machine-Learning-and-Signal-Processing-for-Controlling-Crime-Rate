# Human Scream Detection for Controlling Crime Rate.
<p align="justify"> This project demonstrates an automated human scream detection system using Machine Learning and Deep Learning techniques. Scream detection plays a crucial role in public safety, surveillance, and emergency response systems. In this project, audio recordings are processed, converted into meaningful feature representations (MFCCs), and classified to identify whether a scream is present. This project was developed as part of my final-year project focusing on real-time threat detection and audio-based crime prevention. </p>

## Table of Contents
- [Project Overview](#project-overview)
- [Why I Chose This Project](#why-i-chose-this-project)
- [Problem This Project Solves](#problem-this-project-solves)
- [Dataset](#dataset)
- [Flow of the Project](#flow-of-the-project)
- [Files in This Repository](#files-in-this-repository)
- [Tech Stack Used and Why](#tech-stack-used-and-why)
- [Usage Instructions](#usage-instructions)
- [Results and Insights](#results-and-insights)
- [Author](#author)
- [Contact](#contact)
## Project Overview
<p align="justify"> The objective of this project is to automatically detect human screams from audio samples. Using a deep learning classification model, the system identifies whether a given audio segment contains a scream or not. The project includes steps like audio preprocessing, MFCC feature extraction, model development, evaluation, and prediction. This pipeline enables efficient and accurate acoustic-based threat detection. </p>

## Why Did I Chose This Project?
<p align="justify"> Human scream detection is crucial for applications such as public safety monitoring, surveillance, emergency response, and crime prevention. I chose this project because it involves real-world problem solving using deep learning techniques on audio data. Working on this project helped me understand audio signal processing, feature extraction with MFCC, and building classification models. It also strengthened my ability to develop systems that can turn raw audio data into actionable insights. </p>

## Problem This Project Solves
<p align="justify"> In emergency or high-risk situations, recognizing human screams quickly is critical. Manual monitoring of audio feeds is inefficient and prone to errors. This project provides an automated solution to detect screams, enabling faster responses to potential emergencies, improving public safety, and assisting law enforcement agencies in real-time threat detection. </p>

## Dataset
<p align="justify">
The dataset used consists of labeled audio recordings, categorized as <b>scream</b> and <b>non-scream</b>. It contains a variety of environmental sounds, human vocal expressions, and background noise to make the model robust across different scenarios.
</p>

<p align="justify">
<b>Dataset Link:</b> <a href="https://www.kaggle.com/datasets/whats2000/human-screaming-detection-dataset" target="_blank">Download Human Scream Detection Dataset from Kaggle</a>
</p>

<p align="justify">
For feature extraction, each audio file is preprocessed (trimmed, resampled, converted to mono) and then transformed into <b>MFCC (Mel-Frequency Cepstral Coefficients)</b> features. These features serve as input to the deep learning classification model.
</p>


## Flow of the Project
<p align="justify"> The workflow of this project is designed to transform raw audio into meaningful predictions. The steps include: </p> <p align="justify"> 1. <b>Load Dataset</b><br> Audio files are loaded from scream and non-scream folders. </p> <p align="justify"> 2. <b>Audio Preprocessing</b><br> - Noise reduction<br> - Resampling to a fixed rate<br> - Conversion to mono<br> - Normalization </p> <p align="justify"> 3. <b>Feature Extraction (MFCC)</b><br> MFCCs are extracted from each audio file to convert waveform signals into frequency-based feature representations. </p> <p align="justify"> 4. <b>Splitting the Dataset</b><br> The dataset is divided into training and testing subsets to evaluate model performance. </p> <p align="justify"> 5. <b>Model Building</b><br> Maching Learning Models like SVM , RF and deep learning classification model CNN is built using layers such as:<br> - Dense layers<br> - Dropout for regularization<br> - Softmax/Sigmoid output layer (depending on binary/multi-class setup) </p> <p align="justify"> 6. <b>Model Training</b><br> The model is trained on MFCC feature vectors for optimal classification. </p> <p align="justify"> 7. <b>Evaluation</b><br> Accuracy, loss curves, and confusion matrix are generated to measure model performance. </p> <p align="justify"> 8. <b>Prediction</b><br> The trained model predicts whether new audio samples contain a scream. </p>

## Files in This Repository

<b>scream_detection.ipynb</b> – Jupyter Notebook containing the complete implementation

<b>IEEE Format Paper/</b> – Project Documentation 

<b>Project Report/</b> – Elobrated Project Documentation

<b>requirements.txt</b> – List of dependencies for the project

<b>README.md</b> – Project documentation

## Tech Stack Used and Why

<b>Python</b>: Core programming language for audio analysis and model development

<b>Librosa</b>: Audio processing and MFCC feature extraction

<b>NumPy</b>: Numerical computations

<b>Pandas</b>: Data handling and metadata organization

<b>Matplotlib & Seaborn</b>: Visualization of waveforms, spectrograms, and metrics

<b>TensorFlow / Keras</b>: Deep learning model creation and training

<b>Scikit-learn</b>: Dataset splitting, evaluation metrics, and confusion matrix

<p align="justify"> These tools provide a complete ecosystem for audio processing, feature extraction, deep learning, and evaluation. </p>

## Usage Instructions
<p align="justify"> 1. <b>Clone the repository</b><br> <code>git clone https://github.com/JAHNAVIDINGARI/Human-Scream-Detection-for-controlling-Crime-Rate.git </code> </p> <p align="justify"> 2. <b>Navigate to the project directory</b><br> <code>cd human-scream-detection</code> </p> <p align="justify"> 3. <b>Install dependencies</b><br> <code>pip install -r requirements.txt</code> </p> <p align="justify"> 4. <b>Run the notebook</b><br> Open <b>scream_detection.ipynb</b>, update dataset path if required, and execute all cells to train and evaluate the model. </p>

## Results and Insights
<p align="justify"> The deep learning model trained on the Human Scream Detection dataset achieved good performance in classifying scream and non-scream audio clips. The model was able to learn distinguishing features from the audio signals after preprocessing and MFCC feature extraction. </p> <p align="justify"> Key results from the model include: </p>

The CNN  model out-perfomed and achieved an accuracy of approximately 95% t.

The loss curve showed steady convergence during training, indicating proper learning without overfitting.

Precision, Recall, and F1-Score indicate that the model is reliable in detecting human screams while minimizing false positives.

The confusion matrix shows clear separation between scream and non-scream classes, demonstrating that the model can effectively identify screams even in noisy environments.

<p align="justify"> These results confirm that the approach is robust for real-world applications such as public safety monitoring, emergency detection systems, and surveillance. By deploying this model, authorities can detect distress signals in real-time and respond promptly. </p>

## Authors

<b>Jahnavi Dingari</b>

<b>Sandeep Pulata</b>

<b>Sountharrajan S</b>


## Contact
<p align="justify"> For queries, collaboration, or further discussion regarding this project, please reach out via <b>LinkedIn</b> or <b>email</b>: </p>

<b>LinkedIn:</b> https://www.linkedin.com/in/jahnavi-dingari

<b>Email:</b> <a href="mailto:jahnavidingari04@gmail.com">jahnavidingari04@gmail.com
</a>
