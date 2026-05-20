# AskMyPDF 🧠📄

### AI-Powered PDF Question Answering Chatbot

AskMyPDF is a Retrieval-Augmented Generation (RAG) based chatbot that lets you upload any PDF document and ask questions about it in natural language. It uses LangChain and OpenAI's GPT model to retrieve relevant content from your documents and generate accurate, context-aware answers.

---

## 🚀 Demo

> Upload a PDF → Ask a question → Get an intelligent answer instantly.

---

## 🛠️ Tech Stack

| Layer        | Technology                     |
| ------------ | ------------------------------ |
| Language     | Python 3.10+                   |
| LLM          | OpenAI GPT-3.5 Turbo           |
| Framework    | LangChain                      |
| Vector Store | ChromaDB                       |
| Embeddings   | OpenAI Embeddings              |
| UI           | Streamlit                      |
| PDF Parsing  | LangChain PyPDFDirectoryLoader |

---

## ✨ Features

- 📂 Upload single or multiple PDF files
- 🔍 Semantic search using vector embeddings
- 💬 Conversational Q&A with chat history
- ⚡ RAG pipeline — answers grounded in your document, not hallucinated
- 🎨 Clean, minimal chat UI with fixed input bar

---

## 🧠 How It Works

```
User uploads PDF
      ↓
PDF is parsed and split into chunks (chunk_size=1000, overlap=200)
      ↓
Each chunk is converted to vector embeddings via OpenAI Embeddings
      ↓
Embeddings stored in ChromaDB vector store
      ↓
User asks a question
      ↓
Relevant chunks retrieved via semantic similarity search
      ↓
Retrieved context + question sent to GPT-3.5 Turbo via RAG chain
      ↓
Answer displayed in chat UI
```

---

## 📁 Project Structure

```
AskMyPDF/
├── pdf_chatbot.py       # Main application file
├── documents/           # Uploaded PDFs are saved here (auto-created)
├── requirements.txt     # Python dependencies
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/SowmyaKurapati26/AskMyPDF.git
cd AskMyPDF
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set your OpenAI API key

Create a `.env` file in the root directory:

```
OPENAI_API_KEY=your_openai_api_key_here
```

> Get your API key from [platform.openai.com](https://platform.openai.com/api-keys)

### 5. Run the app

```bash
streamlit run pdf_chatbot.py
```

---

## 📦 Requirements

```
streamlit
langchain
langchain-chroma
langchain-core
langchain-openai
python-dotenv
```

Install all at once:

```bash
pip install streamlit langchain langchain-chroma langchain-core langchain-openai python-dotenv
```

---

## 💡 Example Use Cases

- 📚 Ask questions about a research paper
- 📝 Summarize a long legal or policy document
- 🧑‍🎓 Study from textbook PDFs interactively
- 📊 Extract specific data from reports

---

## 🔮 Future Improvements

- [ ] Support for `.docx` and `.txt` files
- [ ] Persistent chat history across sessions
- [ ] Deploy on Hugging Face Spaces / Streamlit Cloud
- [ ] Add source page citation with each answer
- [ ] Switch between multiple LLM providers (Gemini, Claude)

---

## 🤝 Contributing

Pull requests are welcome! If you'd like to improve AskMyPDF, please:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👩‍💻 Author

**Kurapati Venkata Naga Sowmya**  
[GitHub](https://github.com/SowmyaKurapati26) • [LinkedIn](https://www.linkedin.com/in/sowmya-kurapati-a74a962a1)
