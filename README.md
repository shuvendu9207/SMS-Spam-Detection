# SMS Spam Detection

This project aims to develop a machine-learning model to detect spam messages in SMS text data. It utilizes Natural Language Processing (NLP) techniques and a supervised learning algorithm to classify SMS messages as either spam or non-spam (ham).

---

## Dataset

The dataset used for this project is the **SMS Spam Collection** from the UCI Machine Learning Repository.  
It contains a collection of **5,574 SMS messages**, labeled as spam or ham.

🔗 Dataset Link:  
https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection

The dataset file **sms_spam_dataset.csv** contains:

- **label** → 1 = spam, 0 = ham  
- **text** → SMS message content  

---

## 🛠 Requirements

- Python 3.x  
- pandas  
- numpy  
- scikit-learn  
- nltk  
- matplotlib  


## Usage

Clone the repository or download the project files.

Place the **sms_spam_dataset.csv** file in the project directory.

Run the **sms_spam_detection.py** script.

The script will:

- Load and preprocess the dataset  
- Convert text into numerical features using TF-IDF  
- Train a supervised machine learning model  
- Evaluate performance using several metrics  

You can also modify the `predict` function within the script to classify new custom SMS messages.

## Results

The trained model performed strongly on the test dataset.

| Metric      | Score     |
|-------------|-----------|
| Accuracy    | 97.10 %   |
| Precision   | 100 %     |
| Recall      | 76.19 %   |
| F1-score    | 86.49 %   |

The model showed excellent precision, ensuring almost no false positives, and strong performance across recall and F1-score.

## 🔄 Workflow

                ┌─────────────┐
                │   Dataset   │
                └──────┬──────┘
                       │
         ┌─────────────▼─────────────┐
         │     Text Preprocessing     │
         └─────────────┬─────────────┘
                       │
                ┌──────▼──────┐
                │   TF-IDF    │
                └──────┬──────┘
                       │
                ┌──────▼──────┐
                │ Model Train │
                └──────┬──────┘
                       │
                ┌──────▼──────┐
                │ Evaluation  │
                └──────┬──────┘
                       │
                ┌──────▼──────┐
                │ Prediction  │
                └─────────────┘


## Contact

If you have any questions or suggestions regarding the project, feel free to reach out:

**Shuvendu Kumar Mohapatra**  
Email: **shuvendukumarmohapatra92@gmail.com**
