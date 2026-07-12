For this assignment, I worked with The Metropolitan Museum of Art Collection API. Because the museum records an enormous amount of information for each artwork, I chose to build a small, manageable dataset containing details for a handful of objects. The dataset includes columns such as id, title, artist, culture, period, medium, department, objectDate, classification, primaryImage, primaryImageSmall, and text, which together allow Metassist to provide concise, useful summaries about each piece. Since the goal was to keep the dataset lightweight, I selected a set of object IDs at random to populate it. 

I also called the AI assistant Metassist so that it is self explanatory (Met + Assistant)

Metassist is a multi‑service chat assistant that combines several back‑end tools, applies guardrails, keeps a short memory of the conversation, and presents everything through a simple Gradio interface. First, the system sets up the core services and data pipeline according to the assignment requirements, and then it handles how messages are routed, processed, and displayed to the user.

Nature of the chat client: 
    Metassist is not a single‑model chatbot. It is a router‑based AI assistant that dynamically selects one of several specialized services depending on the user’s message. It behaves like a unified assistant with multiple capabilities:
        Summarizing artworks using the Met Museum API
        Performing semantic search over a local ChromaDB corpus
        Fetching lightweight external summaries via web search
        Falling back to a general chat model with short‑term memory
    Met assist also enforces guardrails, maintains a persona, and uses a bounded memory window to preserve conversational context.
    

Met assist implements 3 services.
1- Met Museum API Service (service 1):
    - it retrives and summarizes artworks using Met Museums public API (https://collectionapi.metmuseum.org/public/collection/v1/objects)
    - it responds to specific hints including 'met', 'museum', 'object'. 
    - It extracts the object ID (number) from the user message, and provides a summary. also a link to the the image of artwork if available.
    - it converts the JSON into an understandable natural language

2- Semantic Search Service (service 2):
    - Retrieve relevant artworks from a small local corpus (corpus.csv) using ChromaDB
    - it responds to specific hints including 'semantic', 'corpus', 'artwork search, or 'art search'.
    - Builds a small dataset by fetching selected Met objects
    - Generates textual descriptions for each object
    - Saves the information to ./data/corpus.csv
    - utilizes LM Studio embedding model
    - Stores embeddings and metadata in a persistent ChromaDB collection
    - searches the collection for semantically similar documents
    - Synthesizes a concise answer using retrieved passages only
    - it keeps the dataset <40MB

3- Web Search Service (Service 3):
    - Provide lightweight external summaries using DuckDuckGo Instant Answer API (https://api.duckduckgo.com/?q={query}&format=json&no_redirect=1&no_html=1)
    - it responds to specific hints including 'internet', 'web', 'search'
    - it calls DuckDuckGo' JSON API
    - extracts the AbstractText field
    - returns a short summary


Fall back Chat Model:
    - it handles general conversations when there is no trigger included.
    - it detects guardrails and restricted topics defined in the system prompt and responds accordingly
        - informs the user of the limitations
    
Memory Management:
    Metassist maintains a shortterm memory,
        - it stores (user_message, assistant_message) pairs
        - keeps only the last 20 turns
        - reconstructs context before sending messages to the chat model
        - avoids complex memory systems

Routing Logic:
    The route_service function determines which service to use based on keywords used. If:
        - 'met', 'museum', 'object' ----> utilizes Met API
        - 'semantic', 'corpus', 'artwork search' ----> Semantic search
        - 'search', 'web', 'internet' ----> Web search
    Otherwise ----> fallback chat model


Chat Handler:
    Relies on chat_fn function and orchestrates the entire system:
        - runs guardrails
        - routes to the correct service
        - falls back to the chat model if needed
        - updates memory
        - returns updated history to the UI


Gradio UI:
    the UI is built using Gradio blocks:
        - gr.Chatbot chat window
        - gr.Textbox text input box
        - a button
        - submit function that calls chat_fn, converts the history into Gradio's format, and updates the chat window and state