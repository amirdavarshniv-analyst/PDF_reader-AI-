# 📄 PDF-Based AI Chatbot Using Google Gemini

## 📌 Project Overview

The **PDF-Based AI Chatbot** is a Generative AI application that allows users to interact with PDF documents through natural language questions.

The application extracts text from uploaded PDF files using PyPDF and integrates Google's Gemini API to generate answers based exclusively on the extracted PDF content.

Built with Python and Gradio, the application provides a simple interactive interface where users can upload documents, ask questions, and receive AI-generated responses in simple language.

## 🎯 Project Objectives

- Develop an AI-powered chatbot for PDF document interaction.
- Extract textual content from PDF documents.
- Integrate Google Gemini for intelligent question answering.
- Generate context-aware answers based only on uploaded PDF content.
- Create an interactive user interface using Gradio.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | AI-powered question answering |
| PyPDF | PDF text extraction |
| Gradio | Interactive web interface |
| Google Gen AI SDK | Gemini model integration |

## ✨ Key Features

### 1. PDF Upload
- Allows users to upload PDF documents.
- Supports PDF file input through the Gradio interface.
- Extracts text from uploaded PDF pages.

### 2. PDF Text Extraction
- Uses PyPDF's `PdfReader` to read PDF documents.
- Extracts textual information from each page.
- Combines extracted content for AI processing.

### 3. AI-Powered Question Answering
- Integrates Google's Gemini model.
- Accepts natural language questions.
- Generates answers using the extracted PDF content.
- Provides explanations in simple language.

### 4. Interactive Chat Interface
- Built using Gradio Blocks.
- Provides an API key input field.
- Includes PDF upload and question input fields.
- Displays upload status and AI-generated answers.

## ⚙️ Project Workflow

1. User enters their Google Gemini API key.
2. User uploads a PDF document.
3. PyPDF extracts text from all PDF pages.
4. Extracted content is stored for further processing.
5. User enters a question related to the PDF.
6. The application sends the PDF content and question to Gemini.
7. Gemini generates an answer based on the provided document.
8. The answer is displayed through the Gradio interface.

## 🏗️ System Architecture

```text
       User
        |
        v
  Gradio Interface
        |
        v
    Upload PDF
        |
        v
   PyPDF Reader
        |
        v
   Extract PDF Text
        |
        v
  User Enters Question
        |
        v
   Prompt Construction
        |
        v
   Google Gemini API
        |
        v
   AI-Generated Answer
        |
        v
   Display Response
```

## 📂 Project Structure

```text
PDF-Based-AI-Chatbot/
│
├── PDF_Reader.ipynb
└── README.md
```

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Install Dependencies

```bash
pip install gradio pypdf google-genai
```

### Step 3: Generate Gemini API Key

- Visit Google AI Studio.
- Generate your Gemini API key.
- Keep the API key secure.

### Step 4: Run the Notebook

Open `PDF_Reader.ipynb` using Google Colab or Jupyter Notebook.

### Step 5: Launch the Application

Execute all notebook cells.

The Gradio application will launch and provide an interactive interface for uploading PDFs and asking questions.

## 🔮 Future Enhancements

- Support multiple PDF document uploads.
- Implement conversation history and chat memory.
- Add document summarization functionality.
- Implement chunk-based text processing for large PDFs.
- Integrate Retrieval-Augmented Generation (RAG).
- Add source page references for generated answers.
- Improve the interface with a chat-style conversation layout.

## 📌 Conclusion

This project demonstrates the practical implementation of Generative AI, Large Language Models, prompt engineering, and document-based question answering.

By combining Python, PyPDF, Gradio, and Google's Gemini API, the application transforms static PDF documents into interactive knowledge sources, making document exploration and information retrieval easier.

