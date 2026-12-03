 Smart AI Library Chatbot

 Project Overview

The Smart AI Library Chatbot is a Python-based library management system integrated with an AI-powered chatbot. It helps students interact with library services, search for books, check book availability, issue and return books, view borrowing history, and receive book recommendations.

The chatbot uses Retrieval-Augmented Generation (RAG) to retrieve relevant library information and generate natural-language responses to user queries.

 Features

1. Library Management

- Search for books by title.
- Display all available books.
- Issue books to students.
- Return borrowed books.
- Track borrowing history.
- Check book categories.
- Recommend books based on categories.

2. AI Chatbot

- Answer questions about library services.
- Provide book details, including author, price, category, and availability.
- Answer questions about library working hours.
- Explain borrowing periods and late return fines.
- Understand natural-language questions.
- Recommend books based on user interests.

3. RAG-Based Question Answering

- Generate text embeddings using Sentence Transformers.
- Store and search embeddings using FAISS.
- Retrieve relevant library information.
- Generate contextual answers using the Qwen language model.

Technologies Used

Technology| Purpose
Python| Main programming language
Sentence Transformers| Text embedding generation
FAISS| Vector similarity search
Hugging Face Transformers| AI language model integration
Qwen2.5-1.5B-Instruct| Natural-language response generation
all-MiniLM-L6-v2| Sentence embedding model
Jupyter Notebook / Google Colab| Development environment

 Project Structure

Smart-AI-Library-Chatbot/
│
├── library chatbot.ipynb
│   └── Main Python notebook
│
└── README.md
    └── Project documentation

 Installation

Install the required Python libraries:

pip install sentence-transformers faiss-cpu transformers sentencepiece accelerate

 How to Run

1. Open the project notebook in Google Colab or Jupyter Notebook.
2. Install the required dependencies.
3. Run the notebook cells in the correct order.
4. Load the sentence embedding model.
5. Generate embeddings for library books and FAQ documents.
6. Create the FAISS vector database.
7. Load the Qwen language model.
8. Start the library chatbot.
9. Select the required option from the main menu.

 Example Questions

Users can ask questions such as:

- What books are available?
- Who is the author of Python Programming?
- What is the price of Harry Potter?
- How many days can I borrow a book?
- What is the late return fine?
- What are the library working hours?
- Can you recommend some programming books?
- Suggest some fiction books.

 Library Rules

The current library management configuration includes:

- Borrowing period: 12 days.
- Late return fine: ₹3 per day.
- Monday to Friday: 9 AM – 5 PM.
- Saturday: 9 AM – 12 PM.
- Sunday: Closed.

 Project Objective

The main objective of this project is to make library services more accessible and convenient through an AI-powered conversational interface. It combines traditional library management functionalities with semantic search and natural-language processing.

 Future Enhancements

- Develop a graphical user interface.
- Integrate a database for permanent book and student records.
- Add student login and authentication.
- Implement real-time book availability updates.
- Add voice-based chatbot interaction.
- Deploy the chatbot as a web application.

Author

Developed as a Python-based AI Library Management and Chatbot project.

---

Project: Smart AI Library Chatbot

Domain: Artificial Intelligence | Python | Natural Language Processing | RAG
