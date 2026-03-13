# Local AI Agent with RAG (Retrieval-Augmented Generation)

## Overview

This project implements a **Local AI Agent using Retrieval-Augmented Generation (RAG)** to answer questions based on restaurant reviews data.

The system uses a **vector database** to store embeddings of reviews and retrieves the most relevant information when a user asks a question. The retrieved context is then used by a **local LLM (Large Language Model)** to generate accurate answers.

This approach improves the quality of responses by grounding them in real data rather than relying only on the model’s general knowledge.

---

## Features

* Local AI question answering system
* Retrieval-Augmented Generation (RAG) pipeline
* Vector database for semantic search
* Works with structured data (CSV restaurant reviews)
* Fast similarity search using embeddings
* Runs locally without external APIs

---

## Project Structure

```
LocalAIAgentWithRAG
│
├── realistic_restaurant_reviews.csv   # Dataset containing restaurant reviews
├── vector.py                          # Code for creating vector embeddings and vector database
├── requirements.txt                   # Python dependencies
├── README.md                          # Project documentation
├── LICENSE                            # License file
│
├── chrome_langchain_db/               # Vector database created by the system
└── __pycache__/                       # Python cache files
```

---

## Technologies Used

* Python
* LangChain
* ChromaDB (Vector Database)
* Ollama (Local LLM)
* CSV Dataset
* Embedding Models
* Retrieval-Augmented Generation (RAG)

---

## How the System Works

1. **Load Dataset**

   * Restaurant reviews are loaded from a CSV file.

2. **Text Processing**

   * Reviews are converted into text documents.

3. **Embedding Generation**

   * Each document is converted into vector embeddings using an embedding model.

4. **Vector Storage**

   * Embeddings are stored in a vector database (ChromaDB).

5. **User Query**

   * The user asks a question.

6. **Similarity Search**

   * The system retrieves the most relevant reviews from the vector database.

7. **LLM Response**

   * The retrieved information is passed to the local language model to generate the final answer.

---

## Installation

### 1. Clone the Repository

```
git clone https://github.com/pankaj425/LocalAIAgentWithRAG.git
cd LocalAIAgentWithRAG
```

### 2. Create Virtual Environment

```
python -m venv venv
```

Activate environment:

Windows:

```
venv\Scripts\activate
```

Mac/Linux:

```
source venv/bin/activate
```

---

### 3. Install Dependencies

```
pip install -r requirements.txt
```

---

### 4. Install Ollama

Download and install:

https://ollama.com

Pull the model:

```
ollama pull llama3
```

---

## Running the Project

Run the program:

```
python vector.py
```

You will see:

```
Ask your question (q to quit):
```

Example questions:

```
What do customers think about the food quality?
Which restaurant has the best reviews?
What are the common complaints?
Summarize the customer feedback.
```

To exit:

```
q
```

---

## Example Workflow

```
User Question
      ↓
Convert Question to Vector
      ↓
Search Similar Reviews
      ↓
Retrieve Context
      ↓
Send Context + Question to LLM
      ↓
Generate Answer
```

---

## Use Cases

* AI-powered review analysis
* Customer feedback summarization
* AI chatbots for business insights
* Semantic search systems
* Knowledge-based question answering

---

## Future Improvements

Possible enhancements:

* Add web interface (Streamlit or React)
* Support multiple datasets
* Add PDF / document ingestion
* Deploy as an API using FastAPI
* Improve UI with chatbot interface

---

## Author

Pankaj Maddheshiya

GitHub:
https://github.com/pankaj425

---

## License

This project is licensed under the MIT License.
