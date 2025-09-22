# 📄 AI-Powered Job Finder

An intelligent resume analyzer and job matcher built with **Streamlit** and **Groq API**.  
Upload your resume and instantly discover tailored job opportunities with detailed insights into your career profile.

---

## 🚀 Features
- 📑 **Resume Parsing** – Extracts text from PDF resumes automatically.  
- 🧠 **Domain Classification** – Identifies if the resume is **technical** or **non-technical**, with industry detection.  
- 💼 **Job History Extraction** – Pulls exact job titles, roles, and career progression.  
- 🎯 **Resume Insights** – Summarizes your resume and suggests **areas for improvement**.  
- 📊 **Key Attributes** – Extracts skills, education, expertise areas, and achievements.  
- 🔍 **Smart Job Search** – Generates optimized job search terms and finds jobs via **LinkedIn**.  
- ✅ **Match Scoring** – Analyzes and ranks job opportunities based on your experience, industry, and skills.  
- 📞 **Contact Info Detection** – Extracts email, phone, and LinkedIn profile automatically.  

---

## 🛠️ Tech Stack
- Streamlit – Interactive web app framework  
- Groq API – LLM-powered resume & job analysis  
- spaCy – NLP model for text processing  
- PDFMiner – Resume PDF text extraction  
- BeautifulSoup – Job description scraping  
- Requests – Fetching job data  

---

## ⚡ Getting Started

### 1️⃣ Clone the Repository
    git clone https://github.com/yourusername/job-finder.git
    cd job-finder

### 2️⃣ Install Dependencies
    pip install -r requirements.txt

### 3️⃣ Set Your API Key
Open `main.py` and add your Groq API key by replacing the placeholder:
    groq_api_key = "YOUR_API_KEY"

### 4️⃣ Run the App
    streamlit run main.py

---

## 📷 Demo
1. Upload your resume (PDF)  
2. Choose a location (or enter custom city)  
3. Get **career insights + ranked job opportunities** in seconds 🎉  

---

## 📌 To-Do / Future Improvements
- ✅ Better job scraping reliability  
- ✅ Support for multiple resume formats (DOCX, TXT)  
- 🔄 Integration with job portals beyond LinkedIn  
- 🌍 Multi-language resume parsing  

---

## 🤝 Contributing
Pull requests are welcome! For major changes, open an issue first to discuss your idea.

---

## 📜 License
This project is licensed under the **MIT License**.

---
