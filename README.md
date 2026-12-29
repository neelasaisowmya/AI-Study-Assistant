# 🧠 AI Study Assistant – Flask Web Application

An AI-powered study assistant built using Python and Flask that helps students learn more efficiently through automated question generation, text summarization, context-based question answering, and personalized study plan generation.

## 🚀 Features

- **Question Generation:** Automatically generates relevant questions from user-provided text.
- **Text Summarization:** Converts lengthy text into concise and meaningful summaries.
- **Question Answering:** Provides answers based on the supplied context.
- **Study Plan Generation:** Creates structured study schedules based on subjects and deadlines using Google Gemini AI.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | Web application framework |
| Hugging Face Transformers | NLP model integration |
| Google Gemini AI | AI-powered study plan generation |
| HTML, CSS, JavaScript | Frontend development |

## 🤖 AI Models Used

| Model | Application |
|---|---|
| `valhalla/t5-base-qg-hl` | Question Generation |
| `facebook/bart-large-cnn` | Text Summarization |
| `distilbert-base-uncased-distilled-squad` | Question Answering |
| Google Gemini AI | Study Plan Generation |

## 🏗️ System Architecture

The application follows a client-server architecture:

1. Users interact with the web interface.
2. Flask handles incoming requests and processes user inputs.
3. Hugging Face Transformer models perform NLP tasks.
4. Google Gemini AI generates personalized study plans.
5. The application displays the generated results through the web interface.

## 📂 Project Structure

```text
AI-Study-Assistant/
│
├── templates/
├── static/
├── app.py
├── config.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd AI-Study-Assistant
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Google Gemini API

- Obtain an API key from Google AI Studio.
- Configure the API key securely using an environment variable.
- Never upload API keys or credentials to GitHub.

### 5. Run the Application

```bash
python app.py
```

Open `http://127.0.0.1:5000/` in your browser.

## 💻 Application Modules

### 1. Question Generation
Generates questions automatically from user-provided text using a T5-based model.

### 2. Text Summarization
Uses the BART model to generate concise summaries from lengthy text.

### 3. Question Answering
Uses DistilBERT to identify relevant answers from the provided context.

### 4. Study Plan Generation
Uses Google Gemini AI to generate structured study schedules based on learning goals, subjects, and deadlines.

## 🔮 Future Enhancements

- Add user authentication and personalized learning profiles.
- Introduce voice-based interactions.
- Improve response quality with additional LLM integrations.
- Deploy the application to a cloud platform.
- Add progress tracking and study performance analytics.

## ⚖️ License

This project is licensed under the MIT License.

## 👩‍💻 Author

**Saisowmya Neela**

- **GitHub:** https://github.com/neelasaisowmya
- **LinkedIn:** https://www.linkedin.com/in/neela-saisowmya/

---

⭐ If you find this project useful, consider giving it a star!
