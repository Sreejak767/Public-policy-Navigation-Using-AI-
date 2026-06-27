# 📘 Public Policy Navigation Using AI

## Overview

Public Policy Navigation Using AI is an AI-powered document analysis application developed using Python and Streamlit. The system allows users to upload policy documents in PDF, DOCX, TXT, JPG, and PNG formats, automatically extracts text using OCR when required, converts the extracted information into structured JSON, and provides document-based question answering using the LLaMA 3.2 language model through Ollama.

---

## Features

* Upload PDF, DOCX, TXT, JPG, and PNG documents.
* Automatic OCR for scanned documents using Tesseract OCR.
* Extract text from both digital and scanned PDFs.
* Convert extracted content into structured JSON format.
* AI-powered chatbot for document-based Question & Answering.
* Conversation history support.
* Download extracted data as a JSON file.
* Interactive web interface built with Streamlit.

---

## Technologies Used

* Python
* Streamlit
* Ollama (LLaMA 3.2)
* Tesseract OCR
* PyPDF2
* pdf2image
* Pillow (PIL)
* python-docx
* JSON

---

## Project Workflow

1. Upload a policy document.
2. Extract text using OCR if the document is scanned.
3. Process and organize the extracted content.
4. Convert the content into structured JSON.
5. Split the document into chunks.
6. Answer user questions using the LLaMA 3.2 model through Ollama.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Sreejak767/Public-policy-Navigation-Using-AI.git
```

Move into the project folder:

```bash
cd Public-policy-Navigation-Using-AI
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run appnew1.py
```

---

## Requirements

* Python 3.10 or above
* Streamlit
* Ollama
* LLaMA 3.2 Model
* Tesseract OCR
* Poppler

Download the LLaMA model:

```bash
ollama pull llama3.2:1b
```

---

## Future Enhancements

* Support multiple document uploads.
* Improve document retrieval using semantic search.
* Deploy the application on the cloud.
* Enhance chatbot accuracy with vector databases.

---

## Author

**Kuntala Sreeja**

B.Tech – Computer Science Engineering (Artificial Intelligence & Machine Learning)

GitHub: https://github.com/Sreejak767
