# **Sentiment Analysis with Neural Networks**


![overview image](images/overview_image.png)


## **Project Overview**

This project implements an end-to-end **Sentiment Analysis system using a Neural Network** to classify customer reviews as **Positive** or **Negative**. Leveraging Natural Language Processing (NLP) and deep learning techniques, the model analyzes unstructured text data to extract meaningful sentiment insights from real-world e-commerce reviews.

The solution covers the full machine learning lifecycle—from data preprocessing and feature engineering to model training, evaluation, and inference—demonstrating how deep learning can be applied to customer feedback analysis and business intelligence.

---

## **Business Problem**

Customer reviews contain valuable insights about product quality, service performance, and customer satisfaction. However, manually analyzing large volumes of textual feedback is inefficient and error-prone.

This project addresses the challenge by:

* Automating sentiment classification of customer reviews
* Enabling scalable and real-time customer feedback analysis
* Supporting data-driven decision-making for customer experience improvement

---

## **Dataset**

* Source: E-commerce customer review data
* Records: ~12,000 raw reviews
* Features used:

  * `Review` – textual customer feedback
  * `StarRatings` – numerical rating used to derive sentiment labels

### **Sentiment Labeling**

* **Positive (1):** Star rating ≥ 3
* **Negative (0):** Star rating < 3

After cleaning and preprocessing, the final dataset contained **11,158 labeled reviews**.

---

## **Data Preprocessing**

The following preprocessing steps were applied:

* Removal of duplicate records
* Handling missing values
* Selection of relevant features
* Conversion of star ratings into binary sentiment labels
* Text normalization and preparation for neural network input

---

## **Model Architecture**

The sentiment classifier was built using **TensorFlow and Keras**, with the following architecture:

* **TextVectorization Layer** – tokenizes and vectorizes raw text
* **Embedding Layer** – learns semantic word representations
* **Global Average Pooling** – aggregates text features
* **Dense Layer (ReLU)** – captures nonlinear patterns
* **Dropout Layer** – reduces overfitting
* **Output Layer (Sigmoid)** – binary sentiment classification

---

## **Model Training**

* Train-validation split: **80% / 20%**
* Loss function: **Binary Cross-Entropy**
* Optimizer: **Adam**
* Evaluation metric: **Accuracy**
* Epochs: **10**
* Batch size: **250**

---

## **Model Performance**

The trained model demonstrated strong and stable performance:

* **Validation Accuracy:** ~91%
* **Balanced Precision and Recall** across both sentiment classes
* **Minimal overfitting**, as observed from training and validation curves

### **Evaluation Metrics**

* Precision, Recall, and F1-score
* Confusion Matrix for class-level performance analysis

---

## **Visualizations**

The project includes key visualizations to support model evaluation:

* Training vs Validation Accuracy
* Training vs Validation Loss
* Confusion Matrix
* Sample Prediction Outputs

These plots confirm effective learning, good generalization, and reliable sentiment classification.

---

## **Inference and Business Application**

In the inference stage, the trained model is applied to unseen customer reviews to generate real-time sentiment predictions. This demonstrates how the solution can be deployed in a business environment to:

* Monitor customer sentiment at scale
* Detect negative feedback early
* Support customer service and product improvement strategies

---

## **Key Results**

* Achieved **high classification accuracy** on unseen data
* Successfully captured contextual meaning using word embeddings
* Demonstrated practical usability through real-world inference examples
* Built a scalable foundation for automated sentiment analysis systems

---

## **Recommendations**

* Extend the model to **multi-class sentiment classification** (positive, neutral, negative)
* Experiment with **advanced NLP models** (LSTM, GRU, BERT)
* Improve handling of ambiguous reviews (e.g., neutral ratings)
* Deploy as an API or integrate into dashboards for real-time sentiment monitoring

---

## **Technologies Used**

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* TensorFlow / Keras
* NLP & Deep Learning

