# AI Resume Analyzer

An intelligent AI-powered Resume Analyzer built with Streamlit, Python, and Natural Language Processing. It parses resumes to extract critical information, predicts job domains, and provides targeted recommendations to improve candidates' profiles.

---

## 🧠 How It Works (Application Logic)

### 1. Resume Parsing
- Users upload their resumes in PDF format.
- The application uses `pdfminer3` and `pyresparser` alongside `spacy` NLP models to accurately extract text and entities from the document.
- **Extracted Data:** Basic Information (Name, Email, Phone), Skills, Keywords, Education, Experience, Projects, etc.

### 2. Analysis & Prediction
- **Experience Level:** Analyzes keywords such as "Internship" or "Experience" along with page counts to predict the candidate's career level (Fresher, Intermediate, Experienced).
- **Domain Prediction:** Matches extracted skills against predefined keyword clusters for specific domains like Data Science, Web Development, Android App Development, iOS Development, and UI/UX Design.

### 3. Smart Recommendations
- **Skill Recommendations:** Based on the predicted job domain, the system recommends additional missing skills that can boost the candidate's hiring chances.
- **Course & Certificate Recommendations:** Suggests highly-rated courses tailored to the predicted domain.
- **Video Content:** Offers curated YouTube videos for resume building and interview preparation.

### 4. Resume Scoring System
- Scans for essential sections like Objective, Education, Experience, Skills, Hobbies, Projects, and Certifications.
- Assigns a dynamic score out of 100 based on the completeness and structure of the resume.

### 5. Admin Dashboard & Analytics
- An administrative panel collects insights on users, displaying analytics such as predicted fields, resume scores, geographical locations (via IP geolocation), and user feedback using Plotly pie charts.
- Allows admins to download consolidated applicant data in CSV format.

---

## 🚀 Setup & Installation

Follow these steps to get the application running on your local machine:

### Prerequisites
1. **Python:** Version 3.9 or higher.
2. **MySQL:** Installed and running locally.
3. **Microsoft C++ Build Tools:** Required for compiling certain NLP dependencies.

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/shresth16k/AI-resume-analyzer.git
   cd AI-resume-analyzer
   ```

2. **Create and Activate a Virtual Environment**
   ```bash
   python -m venv venvapp
   # For Windows
   venvapp\Scripts\activate
   # For macOS/Linux
   source venvapp/bin/activate
   ```

3. **Install Dependencies**
   Navigate to the `App` directory and install the required Python packages.
   ```bash
   cd App
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```

4. **Database Configuration**
   - Open your MySQL command line or workbench and create a database named `cv`:
     ```sql
     CREATE DATABASE cv;
     ```
   - Open `App.py` and update the MySQL connection credentials to match your local setup:
     ```python
     connection = pymysql.connect(host='localhost', user='root', password='YOUR_PASSWORD', db='cv')
     ```

5. **Run the Application**
   ```bash
   streamlit run App.py
   ```
   
The application will start a local server. You can view the client-side app, the feedback panel, and the admin dashboard directly in your browser.

---

**Developed by Shresth Kesarwani**
