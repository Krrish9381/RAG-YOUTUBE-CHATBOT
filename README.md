# 🎬 YouTube RAG Chatbot

An AI-powered conversational chatbot that allows users to ask questions about YouTube videos using Retrieval-Augmented Generation (RAG), LangChain, Groq LLM, Hugging Face Embeddings, FAISS and Gradio.

## 🚀 Features

- Extract transcripts directly from YouTube videos.
- Process and split transcripts into meaningful text chunks.
- Generate semantic embeddings using Hugging Face.
- Perform similarity search using FAISS.
- Generate context-aware responses using Groq LLM.
- Interactive chatbot interface built with Gradio.
- Support for multiple questions about a processed video.
- Free-tier API integration without requiring an OpenAI API key.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| LangChain | RAG pipeline orchestration |
| Groq | LLM inference |
| Hugging Face | Text embeddings |
| FAISS | Vector database |
| YouTube Transcript API | Transcript extraction |
| Gradio | Interactive frontend |
| Google Colab | Development environment |

## 🧠 Project Architecture

```mermaid
flowchart TD
    A[YouTube Video URL] --> B[Transcript Extraction]
    B --> C[Text Chunking]
    C --> D[Hugging Face Embeddings]
    D --> E[FAISS Vector Store]
    F[User Question] --> G[Similarity Search]
    E --> G
    G --> H[Relevant Context]
    H --> I[Prompt Augmentation]
    F --> I
    I --> J[Groq LLM]
    J --> K[Generated Answer]
    K --> L[Gradio Interface]
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YouTube-RAG-Chatbot.git
cd YouTube-RAG-Chatbot
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 🔑 API Key Configuration

Create a free Groq API key at:

https://console.groq.com/keys

Enter your API key securely when prompted by the notebook.

## ▶️ How to Run

1. Open `YouTube_RAG_Chatbot.ipynb` in Google Colab or Jupyter Notebook.
2. Execute the cells sequentially.
3. Enter your Groq API key.
4. Launch the Gradio interface.
5. Enter a YouTube video URL.
6. Click Process Video.
7. Ask questions about the video.

## 📚 Concepts Implemented

- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)
- Semantic Search
- Text Embeddings
- Vector Databases
- Prompt Engineering
- LangChain Expression Language (LCEL)
- Document Chunking
- Similarity Search

## ⚠️ Limitations

- YouTube videos must have accessible captions.
- Regional restrictions and cloud IP blocking may prevent transcript extraction.
- Responses depend on the quality of the transcript and retrieved context.
- Groq free-tier API rate limits apply.
- The Gradio public link is temporary.

## 🔮 Future Improvements

- History-aware conversational retrieval.
- Support for multiple YouTube videos.
- Multilingual embeddings.
- Timestamp-based source citations.
- Automatic speech-to-text for videos without captions.
- Persistent vector database.
- Permanent cloud deployment.

## 👨‍💻 Author

Developed as a hands-on Generative AI and Natural Language Processing project.

## ⭐ Support

If you find this project useful, consider giving the repository a star.


## 📸 Application Demo

### Frontend Interface

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0d8fc261-5dbe-4d68-8bf7-fec27351bfa1" />


### Chatbot Response

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/456964cf-0625-47a6-a4ea-fa2601451f38" />

