Heart Disease Dataset Analysis ❤️

Overview 📋

This project analyzes the UCI Heart Disease dataset to explore relationships between patient characteristics and heart disease outcomes. The analysis examines various health indicators including cholesterol levels, age, blood pressure, and heart rate.

Dataset Details 📊

Source: UCI Heart Disease Dataset

File: heart_disease_uci.csv

Records: 920 patients

Features:

🆔 id - Patient identifier

👴 age - Patient age

👫 sex - Gender (0 = female, 1 = male)

💔 cp - Chest pain type

🩸 trestbps - Resting blood pressure

🧪 chol - Serum cholesterol

🍬 fbs - Fasting blood sugar > 120 mg/dl

📈 restecg - Resting electrocardiographic results

❤️ thalach - Maximum heart rate achieved

🏃 exang - Exercise-induced angina

📉 oldpeak - ST depression induced by exercise

↗️ slope - Slope of peak exercise ST segment

🩺 ca - Number of major vessels colored by fluoroscopy

🧬 thal - Thalassemia

⚠️ num - Heart disease presence (0 = no disease, 1-4 = disease severity)

Project Goals 🎯

🧹 Perform data cleaning and handle missing values

🔍 Conduct exploratory data analysis (EDA) on feature distributions

📊 Analyze relationships between features and heart disease

📈 Create visualizations to illustrate key insights

📋 Generate statistical summaries of key metrics

Analysis Performed 🔬

🧼 Data Preprocessing: Handled missing values using median (numerical) and mode (categorical) imputation

📐 Statistical Analysis: Calculated mean, median, and standard deviation for numerical features

👥 Grouped Analysis: Examined cholesterol and heart rate trends across age groups and sex

🎨 Visualizations: Created histograms, scatter plots, line plots, and bar charts

Tools & Libraries 🛠️

🐍 Python 3.x

🐼 Pandas for data manipulation

📊 Matplotlib and Seaborn for visualization

Key Insights 💡

📈 Cholesterol and maximum heart rate show identifiable trends with age

👥 Heart disease prevalence varies by sex and age group

🔗 Moderate correlations exist between certain features and disease presence

Getting Started 🚀

bash

# Clone the repository
git clone [repository-url]

# Install dependencies

pip install pandas matplotlib seaborn

# Run analysis
python heart_disease_analysis.py
Project Structure 📁
text
heart-disease-analysis/
├── heart_disease_uci.csv
├── heart_disease_analysis.py
├── plots/
│   ├── cholesterol_histogram.png
│   ├── age_vs_cholesterol_scatter.png
│   └── cholesterol_by_sex.png
└── README.md
