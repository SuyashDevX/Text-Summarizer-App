# AI-Powered Text Summarizer

An end-to-end NLP web application that generates concise summaries from text and conversations using a fine-tuned T5 Transformer model. The application integrates a FastAPI backend with an interactive web interface for text summarization.

## 🚀 Features

- Abstractive text and conversation summarization.
- Fine-tuned T5 Transformer model.
- Interactive and user-friendly web interface.
- REST API powered by FastAPI.
- Automatic CPU/GPU device selection.
- Pre-trained model weights hosted on Hugging Face.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | FastAPI, Uvicorn |
| Deep Learning | PyTorch |
| NLP Model | T5 Transformer |
| Model Integration | Hugging Face Transformers |
| Template Engine | Jinja2 |
| Language | Python |

## 🧠 Application Workflow

```text
User Input
    ↓
Text Preprocessing
    ↓
T5 Tokenizer
    ↓
Fine-tuned T5 Transformer
    ↓
Summary Generation
    ↓
FastAPI Response
    ↓
Web Interface
```

## 📂 Project Structure

```text
TextSummarizerApp/
├── app.py
├── index.html
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/SuyashDevX/Text-Summarizer-App.git
cd Text-Summarizer-App
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Start the application**

```bash
python -m uvicorn app:app --reload
```

**4. Open in your browser**

```text
http://127.0.0.1:8000
```

The trained model is automatically downloaded from Hugging Face during the first execution.

## 🤗 Trained Model

The fine-tuned T5 model and tokenizer are hosted on Hugging Face.

- **Architecture:** T5 (Text-to-Text Transfer Transformer)
- **Task:** Abstractive Text Summarization
- **Framework:** PyTorch
- **Model Weights:** Safetensors

[View Model on Hugging Face](https://huggingface.co/SuyashDev05/T5-Text-Summarizer)

## 📌 Future Improvements

- Support for longer documents.
- PDF and text file summarization.
- Model evaluation using ROUGE metrics.
- Customizable summary length.
- Cloud deployment.

## 👨‍💻 Author

**Suyash Vishwakarma**

[GitHub](https://github.com/SuyashDevX)

---

⭐ If you find this project useful, consider giving it a star!
