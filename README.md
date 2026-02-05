# 📊 Student Performance Dashboard

An interactive machine learning-powered dashboard for analyzing and predicting student performance with personalized recommendations.

## 🚀 Features

- **Student Analysis**: Detailed profile with demographics and academic information
- **Performance Prediction**: ML-based grade prediction using Random Forest
- **Cluster Analysis**: Student grouping using K-Means clustering
- **Personalized Recommendations**: AI-generated improvement suggestions
- **Interactive Visualizations**: 6 different plot types for comprehensive analysis
- **Similar Student Matching**: Find peers with similar characteristics

## 🛠️ Technologies Used

- **Python 3.13+**
- **Data Science**: pandas, numpy, scikit-learn
- **Visualization**: plotly, matplotlib, seaborn
- **Web Dashboard**: HTML/CSS, IPython Display

## 📁 Project Structure
## 📊 Dataset Information

The dataset includes information about students' academic performance, study habits, and personal attributes. Key features include:

- **Demographics**: Age, Gender, High School Type
- **Academic**: Grades, Study Hours, Attendance
- **Habits**: Reading, Note-taking, Listening skills
- **External Factors**: Scholarship, Transportation

## 🔧 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/student-performance-dashboard.git
   cd student-performance-dashboard

   python -m venv venv
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt

jupyter notebook student_performance.ipynb