# Building LLM Applications

A step-by-step walk through the pieces of a retrieval-augmented generation (RAG) application: preparing and chunking data, embedding it, storing it in a vector database, searching and re-ranking, and running the whole pipeline on a local LLM.

Each folder covers one step. Notebooks open in Google Colab from the badge at their top.

| Step | What's inside |
|---|---|
| [2. Data preparation](2_Data_Preparation) | Why and how to chunk documents for RAG. Notebook: [loading documents](2_Data_Preparation/data_loading.ipynb). |
| [3. Embeddings](3_Sentence_BERT) | Embedding methods, from word vectors to Sentence-BERT. |
| [4. Vector databases](4_Vector_Database) | Storing and retrieving embeddings, and how to choose a vector database. |
| [5. Semantic search](5_Semantic_Search) | Retrieve and re-rank with a bi-encoder and a cross-encoder. Notebooks: [search within a document](5_Semantic_Search/in_document_search.ipynb), [retrieve and re-rank over Simple Wikipedia](5_Semantic_Search/retrieve_rerank_simple_wikipedia.ipynb). |
| [7. Local LLMs with Ollama](7_Ollama) | Two PDF chatbots that run entirely on your machine: [one with ChromaDB and Sentence Transformers](7_Ollama/local-pdf-chatbot), and [one deployed with Docker Compose](7_Ollama/docker-pdf-chatbot). |

Steps 1, 6 and 8 (introduction, the LLM and conversation summaries, and deployment on AWS SageMaker) are placeholders for now.

## Run a chatbot

Each chatbot folder has its own README with setup steps. You'll need Python 3 and [Ollama](https://ollama.com).

## Tools

Python, LangChain, Sentence Transformers, ChromaDB, Ollama, Streamlit, Docker
