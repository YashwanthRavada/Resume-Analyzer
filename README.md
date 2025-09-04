📝 Resume Analyser - Colab Based ML Project

A Machine Learning and NLP-based solution built on Google Colab that classifies resumes into job domains and parses resume content from PDF files. This project streamlines resume screening using TF-IDF and Random Forest Classifier.

🚀 Features

Classifies resumes into domains like Data Science, Web Development, HR, etc.

Parses PDF resumes and extracts relevant text.

Entire pipeline (preprocessing, training, prediction) runs in Google Colab.

Lightweight, no deployment or hosting required.

🧟‍♂️ Technologies Used

Python

Google Colab – Development environment

Scikit-learn – ML pipeline with Random Forest Classifier

PyPDF2 – PDF parsing

re (Regex) – Resume content cleaning

TF-IDF Vectorizer – Feature extraction from text

Pickle – Model serialization for reuse

📁 File Structure

Resume-Analyser-Colab/
│
├── Resume_Analyser_Colab.ipynb      # Main Colab notebook
├── UpdatedResumeDataSet.csv         # Labeled resume dataset
├── model.pkl                        # Trained ML model
├── vectorizer.pkl                   # TF-IDF vectorizer
└── README.md                        # Project documentation

▶️ How to Run

Open the notebookOpen in Google Colab and upload Resume_Analyser_Colab.ipynb.

Upload required files

UpdatedResumeDataSet.csv for training

model.pkl and vectorizer.pkl (optional, for direct prediction)

Follow the notebook instructions

Train or load model

Upload PDF resume

Predict domain and parse content

📊 Model Details

Algorithm: Random Forest Classifier

Vectorization: TF-IDF

Dataset: Manually labeled resumes (UpdatedResumeDataSet.csv)

Accuracy: ~92% (based on test set)

📌 Future Enhancements

Add support for .docx resumes

Integrate Named Entity Recognition (NER) for better parsing

Optional Streamlit version for GUI

📄 License

This project is open-source and licensed under the MIT License.

👨‍💻 Author

Namala DhanushB.Tech CSE, SRM University
📧 dhanush_namala@srmap.edu.in

