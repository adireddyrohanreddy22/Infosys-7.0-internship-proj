# Infosys-7.0-internship-proj
personalised TED talks recommendation system using ml
# Personalized TED Talks Recommendation System Using Machine Learning

## Project Overview

The **Personalized TED Talks Recommendation System** is a content-based recommendation application developed using Machine Learning techniques. It recommends TED Talks that are similar to a user's selected talk by analyzing textual information such as titles, topics, descriptions, and transcripts.

The system uses **TF-IDF Vectorization** to convert textual data into numerical feature vectors and **Cosine Similarity** to measure the similarity between talks. A Streamlit web application provides an interactive interface for exploring TED Talks and viewing recommendations.

## Problem Statement

TED offers a large collection of talks covering different subjects and domains. Finding talks related to a user's interests can be time-consuming.

This project addresses the problem by developing a recommendation system that identifies and suggests relevant TED Talks based on the content of a selected talk.

## Objectives

- Develop a content-based TED Talks recommendation system.
- Perform text preprocessing on TED Talks data.
- Apply TF-IDF Vectorization to extract important textual features.
- Use Cosine Similarity to calculate similarity between talks.
- Recommend the Top 5 or Top 10 similar TED Talks.
- Develop an interactive web application using Streamlit.
- Evaluate recommendation performance using standard evaluation metrics.

## Dataset

The project uses a TED Talks dataset containing information about individual talks.

**Important dataset features:**

| Feature | Description |
|---|---|
| title | Title of the TED Talk |
| topics | Topics associated with the talk |
| description | Short description of the talk |
| transcript | Full transcript of the talk |
| speaker_1 | Speaker name |
| views | Number of views |
| duration | Duration of the talk |
| url | TED Talk URL |

Dataset file: `ted_talks_final_cleaned.csv`

## Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Text Processing:** TF-IDF Vectorizer
- **Similarity Calculation:** Cosine Similarity
- **Data Visualization:** Matplotlib
- **Web Application:** Streamlit
- **Development Environment:** Google Colab

## Methodology

### 1. Data Collection
Collected TED Talks dataset containing titles, topics, descriptions, transcripts, and other relevant information.

### 2. Data Preprocessing
- Handled missing values.
- Removed unnecessary text and unwanted characters.
- Combined relevant textual features.
- Prepared the text data for vectorization.

### 3. TF-IDF Vectorization

Term Frequency–Inverse Document Frequency (TF-IDF) converts textual information into numerical vectors and assigns importance to words based on their occurrence across documents.

### 4. Cosine Similarity

Cosine Similarity measures the similarity between the selected TED Talk and other talks by comparing their TF-IDF vectors.

### 5. Recommendation Generation

The system ranks TED Talks according to their similarity scores and displays the most relevant recommendations.

### 6. Streamlit Application

A user-friendly interface allows users to:
- Search and select a TED Talk.
- View the selected talk's information.
- Get the Top 5 or Top 10 similar recommendations.
- Explore recommendation similarity scores.
- Access the original TED Talk through its URL.

## System Workflow

```text
TED Talks Dataset
       |
       v
Data Cleaning and Preprocessing
       |
       v
Text Feature Combination
       |
       v
TF-IDF Vectorization
       |
       v
Cosine Similarity Calculation
       |
       v
Similarity-Based Ranking
       |
       v
Top 5 / Top 10 Recommendations
       |
       v
Streamlit Web Application
```

## Evaluation Metrics

The recommendation system can be evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Precision@K | Measures the proportion of recommended talks considered relevant. |
| Recall@K | Measures how many relevant talks are retrieved. |
| NDCG@K | Evaluates the ranking quality of recommendations. |
| MAP@K | Measures average precision across ranked recommendations. |

The system evaluates recommendations at **K = 5 and K = 10**.

**Note:** When relevance is defined using shared topics, these metrics represent topic-overlap-based evaluation rather than actual user satisfaction.

## Project Structure

```text
TED-Talks-Recommendation-System/
│
├── app.py
├── ted_talks_final_cleaned.csv
├── requirements.txt
├── README.md
│
└── notebooks/
    └── TED_Talks_Recommendation.ipynb
```

*The structure above is a suggested organization. Adjust the filenames and folders to match your actual repository.*

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd TED-Talks-Recommendation-System
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Streamlit Application

```bash
streamlit run app.py
```

### Step 5: Open the Application

Open the local URL displayed in your terminal, usually:

```text
http://localhost:8501
```

## Requirements

Create a `requirements.txt` file with the required libraries:

```text
pandas
numpy
scikit-learn
matplotlib
streamlit
```

## Future Enhancements

- Implement hybrid recommendation techniques.
- Include user preferences and feedback.
- Improve recommendations using advanced NLP models.
- Add filtering by topics, speakers, and views.
- Deploy the application on a cloud platform.
- Improve personalization using user interaction history.

## Conclusion

The Personalized TED Talks Recommendation System demonstrates how Machine Learning and Natural Language Processing techniques can be used to recommend relevant content. By combining TF-IDF Vectorization and Cosine Similarity, the system identifies similar TED Talks and presents recommendations through an interactive Streamlit application.

## Author

**Adireddy Rohan Reddy**  
M.Sc. Data Science  
REVA University
