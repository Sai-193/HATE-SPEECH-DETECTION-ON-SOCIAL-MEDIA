📌 Overview:
     Hate Speech Detection on Social Media is a deep learning–based Natural Language Processing (NLP) system that automatically classifies social media text into HATE, OFFENSIVE, or CLEAN categories.
     The project uses a hybrid neural network architecture combining CNN, GRU, and LSTM to capture contextual and sequential patterns in text.
     This system helps in detecting harmful online content and promoting safer digital communities.

🎯 Objectives:
  * Identify and classify hate speech in social media text.
  * Distinguish between offensive language and actual hate speech.
  * Build an accurate deep learning classification model.
  * Support automated moderation of online platforms.

🧠 Model Architecture: 
  * The proposed hybrid deep learning model combines:
      CNN → captures local word patterns.
      LSTM → learns long-term dependencies.
      GRU → captures contextual sequence information.

📊 Dataset:
  Source: VLSP Hate Speech Detection Dataset
     * Total samples: 25,431
        * Training: 20,345
        * Testing: 5,086
 Class distribution (training):
     * CLEAN: 18,614
     * OFFENSIVE: 1,022
     * HATE: 709

⚙️ Text Preprocessing:
  * Lowercasing text
  * Removing URLs and special characters
  * Stopword removal
  * Tokenization
  * Word embedding representation

📈 Model Performance:
       Model	F1-Score
         CNN	60.14
        LSTM	56.92
         GRU	53.36
   Hybrid CNN-GRU-LSTM achieved best classification performance.

🛠️ Technologies Used:
      * Python
      * TensorFlow / Keras
      * NLP
      * Deep Learning
      * Pandas, NumPy
      * Jupyter Notebook

📂 Project Structure:
Hate-Speech-Detection/
│
├── train.csv
├── test.csv
├── dev.csv
├── stopwords.txt
├── model.keras
│
├── Hate Speech Detectiton Code.ipynb
├── IEEE_Conference_Hate Speech Detection.pdf
├── Hate Speech Detection.ppt.pptx
│
└── README.md

▶️ How to Run the Project:
    1️⃣ Install Dependencies:
          pip install tensorflow pandas numpy scikit-learn nltk
    2️⃣ Open Notebook:
          jupyter notebook "Hate Speech Detectiton Code.ipynb"
    3️⃣ Train / Load Model:
          * Training uses train.csv
          * Testing uses test.csv
          * Saved model: model.keras

📌 Input & Output
      * Input: 
           Social media text/comment
      * Output:
           HATE
           OFFENSIVE
           CLEAN

🚀 Applications:
      * Social media moderation
      * Cyberbullying detection
      * Online community monitoring
      * Harmful content filtering

🔮 Future Work:
     * Multilingual hate speech detection
     * Real-time moderation system
     * Transformer models (BERT/RoBERTa)
     * Web or mobile deployment
     * Bias mitigation in datasets

📄 Reference:
       IEEE Conference Paper included in repository:
              “Hate Speech Detection on Social Media Text using GRU-LSTM-CNN Model”
 ✅ Conclusion
        This project demonstrates that hybrid deep learning architectures combining CNN, GRU, and LSTM can effectively detect hate speech in social media text. 
        The system contributes toward safer online environments through automated harmful content detection.


    

