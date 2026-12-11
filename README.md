# AI-Powered HR Assistant (RAG Chatbot)

A Retrieval-Augmented Generation (RAG) chatbot that answers questions from a policy PDF. Answers are grounded only in the retrieved document context.

> Built as a course project in the Applied Generative AI program (IIT Madras Pravartak, Simplilearn).

## How it works

1. Load the PDF (PyPDFLoader)
2. Split into chunks (RecursiveCharacterTextSplitter, chunk size 1000, overlap 150)
3. Create embeddings (OpenAI `text-embedding-3-small`)
4. Store them in a ChromaDB vector store
5. Retrieve the most relevant chunks for each question
6. Generate the answer with `gpt-4o-mini` using a LangChain (LCEL) chain
7. Chat interface built with Gradio

## Tech stack

Python, LangChain, OpenAI API, ChromaDB, Gradio, Google Colab

## Dataset

The Nestlé Code of Business Conduct (public PDF, 36 pages, 93 chunks). Download it from the Nestlé website and upload it to Colab before running. The PDF is not included in this repo.

## How to run

1. Open `Nestle_HR_Assistant.ipynb` in Google Colab
2. Upload the PDF (the notebook expects `code_of_business_conduct_en.pdf`)
3. Run all cells. Enter your OpenAI API key in the hidden input box when asked (never hard-code it)
4. Ask questions in the Gradio chat

## Notes

- The course used `gpt-3.5-turbo`, which is retired, so I switched to `gpt-4o-mini`.
- The course dataset had no HR policy PDF, so I used the public Nestlé Code of Business Conduct.
- If the answer is not in the document, the chatbot replies that it could not find it instead of guessing.

## Author

Priyanka Ganesan | Senior .NET Full Stack Developer | [LinkedIn](https://www.linkedin.com/in/priyanka-ganesan-9a4ab61b4)
