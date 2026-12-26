# 🎓 StudyMate – AI-Powered Student Learning Assistant ( Study Material Analysis & Exam Preparation Platform )

StudyMate is an AI-powered learning assistant designed to help students understand study materials, generate quizzes, identify weak areas, and organize their exam preparation.

Developed as a GenAI hackathon project under the IBM–SWEC collaboration, StudyMate integrates IBM Granite 3.3 (2B) Instruct with document processing and semantic search capabilities to create an interactive learning experience.

## ✨ Key Features

### 📤 1. Study Material Upload
- Upload PDF, PPT, PPTX, DOCX, and image files.
- Extract text from different document formats.
- Process uploaded materials for further analysis.

### 🧠 2. Knowledge Extraction
- Extract definitions, formulas, and key terms from study materials.
- Organize extracted information into categories.
- Display extracted knowledge through an interactive interface.

### 🔍 3. AI-Powered Question Answering
- Ask questions based on uploaded study materials.
- Retrieve relevant content using semantic similarity search.
- Generate contextual answers using IBM Granite.
- Includes Smart Answer, Search Only, and ELI5 modes.

### 📝 4. Quiz Generation
- Generate quizzes from uploaded study materials.
- Supports multiple-choice questions (MCQs), True/False, and Fill-in-the-Blanks.
- Choose quiz difficulty and number of questions.
- Submit answers and view results.

### 📊 5. Learning Analytics
- Track quiz performance.
- Calculate scores and percentages.
- Identify weak areas based on incorrect answers.
- Monitor learning progress through analytics.

### 📅 6. Personalized Study Plan
- Generate a study plan based on the number of days remaining until an exam.
- Use identified weak areas to guide revision.
- Organize preparation into daily tasks.

### 🃏 7. Flashcards
- Generate flashcards from extracted definitions and formulas.
- Reveal answers for quick revision.
- Support concept recall and self-study.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend / UI | Streamlit |
| Generative AI | IBM Granite 3.3 (2B) Instruct |
| AI Model Integration | Hugging Face Inference API |
| Embeddings | Hugging Face Sentence Transformers |
| Vector Database | FAISS |
| Document Processing | PyPDF2, python-pptx, python-docx |
| Image Text Extraction | EasyOCR, Pillow |
| Text Processing | LangChain Text Splitters |
| Other Libraries | Requests, NumPy, Python-dotenv |

## ⚙️ How It Works

1. Students upload their study materials.
2. The application extracts text from supported documents.
3. Extracted content is divided into smaller chunks.
4. Hugging Face embeddings convert the text into vector representations.
5. FAISS stores the vectors and retrieves relevant content through similarity search.
6. IBM Granite generates contextual answers and quiz questions.
7. Quiz performance is analyzed to identify weak areas.
8. Study plans and flashcards support further revision.

## 🚀 Installation & Setup

### Prerequisites
- Python 3.9 or later
- pip
- Hugging Face account and API token

### 1. Clone the Repository

```bash
git clone https://github.com/Hasinipasupureddi/Hackathon-Project.git
```

### 2. Navigate to the Project Directory

```bash
cd Hackathon-Project
```

### 3. Install Dependencies

```bash
pip install streamlit requests python-dotenv
pip install PyPDF2 python-pptx python-docx
pip install easyocr pillow numpy
pip install langchain-text-splitters
pip install langchain-huggingface langchain-community
pip install faiss-cpu transformers
```

### 4. Configure Hugging Face API Key

Set your Hugging Face API token as an environment variable.

**Windows PowerShell:**
```powershell
$env:HUGGINGFACE_API_KEY="your_huggingface_api_key"
```

**Linux / macOS:**
```bash
export HUGGINGFACE_API_KEY="your_huggingface_api_key"
```

Alternatively, configure the key through Streamlit secrets.

### 5. Run the Application

```bash
streamlit run StudyMate.py
```

The application will open in your browser through Streamlit.

**Note:** The application also includes an optional local Transformers pipeline mode, configurable through the `USE_PIPELINE` environment variable.

## 🎯 Project Objective

The main objective of StudyMate is to make exam preparation more interactive and organized by combining document understanding, AI-powered question answering, automated quiz generation, and learning analytics in one platform.

## 🏆 Hackathon Achievement

- Developed as part of the IBM–SWEC GenAI hackathon collaboration.
- Selected among the **Top 10 hackathon projects**.
- Represented Sridevi Women's Engineering College's CSE (AI & ML) department.

## 👩‍💻 Project Repository

**GitHub:** https://github.com/Hasinipasupureddi/Hackathon-Project

---

*StudyMate – Making Learning Smarter, More Interactive, and Organized.*
