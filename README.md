# AI Resume Analyzer

## Offline Resume Analysis using Ollama + Streamlit

This project is a simple and practical AI-powered resume analyzer built with Python. It lets a user upload a PDF resume, extract the text, and analyze it using a local large language model through Ollama. The app provides a structured resume report including an ATS score, summary, strengths, weaknesses, missing skills, improvement suggestions, suitable job roles, and interview questions.

The best part is that it works offline, which makes it useful for local experimentation and privacy-friendly resume review.

---

## ✨ Project Goal

The goal of this project is to demonstrate how AI can be used for resume screening in a lightweight and accessible way. Instead of relying on cloud APIs, the project uses a local model via Ollama and a friendly web interface built with Streamlit.

---

## 🛠️ Technologies Used

- Python
- Streamlit for the web interface
- Ollama for running the local AI model
- PyPDF2 for extracting text from PDF resumes
- Qwen2.5:3b as the local language model

---

## 📋 Step-by-Step Project Flow

1. Upload a Resume
   - The user uploads a PDF file through the Streamlit interface.

2. Read the Resume Content
   - The uploaded PDF is processed and its text is extracted page by page.

3. Build a Smart Prompt
   - A carefully designed prompt is created to instruct the AI to analyze the resume like an HR expert.

4. Send the Data to Ollama
   - The extracted resume text is passed to the local LLM running through Ollama.

5. Generate the Analysis Report
   - The AI returns a structured report with useful hiring insights.

6. Display and Download the Result
   - The report is shown in the browser and can be downloaded as a text file.

---

## 🧠 How the Code Works

### 1. Streamlit App Interface

The file [app.py](app.py) creates the user interface.

It does the following:

- Sets up the page title and layout
- Adds a file uploader for PDF resumes
- Shows a button to analyze the uploaded resume
- Displays the AI-generated analysis and provides a download option

### 2. PDF Text Extraction

The file [pdf_reader.py](pdf_reader.py) extracts text from the uploaded PDF.

It uses PyPDF2 to:

- Open the PDF file
- Read each page
- Collect the text from all pages
- Return it as a single string

### 3. Resume Analysis Logic

The file [analyzer.py](analyzer.py) handles the AI analysis.

It:

- Reads the prompt from [prompts.py](prompts.py)
- Formats the resume text into the prompt
- Sends the prompt to the Ollama model
- Returns the generated response

### 4. Prompt Design

The file [prompts.py](prompts.py) defines the instruction prompt.

It tells the model to produce output in a structured format, including:

- ATS score
- Resume summary
- Strengths
- Weaknesses
- Missing skills
- Improvement suggestions
- Suitable job roles
- Interview questions

---

## 📁 Project Structure

- [app.py](app.py) - Main Streamlit app
- [analyzer.py](analyzer.py) - Connects to Ollama and analyzes the resume
- [pdf_reader.py](pdf_reader.py) - Extracts text from PDF resumes
- [prompts.py](prompts.py) - Defines the AI prompt
- [requirements.txt](requirements.txt) - Python dependencies

---

## ▶️ Installation and Run Guide

### 1. Clone the project

```bash
git clone <your-repo-url>
cd ollama-bootcamp
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

On Windows:

```powershell
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install and run Ollama

Make sure Ollama is installed on your system. Then pull the model used by this project:

```bash
ollama pull qwen2.5:3b
```

Start the Ollama service if needed:

```bash
ollama serve
```

### 5. Run the Streamlit app

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal.

---

## 📌 Example Output

The analyzer can generate a report like this:

- ATS Score: 78/100
- Resume Summary: Strong technical background with good project experience
- Strengths: Clear structure, relevant skills, solid experience
- Weaknesses: Missing measurable achievements and certifications
- Missing Skills: Cloud deployment, DevOps basics
- Improvement Suggestions: Add KPIs and tailor the resume to a specific role
- Suitable Job Roles: Data Analyst, Software Engineer, QA Specialist
- Interview Questions: Questions based on the resume content and experience

---

## 🚀 Future Improvements

This project can be expanded with:

- Support for DOCX and TXT resume formats
- Better UI with charts and styling
- Resume scoring based on keywords and job descriptions
- Save and compare multiple resumes
- Integration with job-specific ATS checks

---

## ✅ Summary

This project is a great starting point for building AI-based resume analysis tools locally. It combines the power of Ollama with a simple Streamlit interface to create a practical and privacy-friendly application for resume screening.
