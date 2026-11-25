# Statistics RAG Assistant

A Streamlit app that answers questions about statistical techniques using a PDF, local vector search, and the NVIDIA API.

## Requirements

- Python 3.10 or later
- An NVIDIA API key

## Setup

1. Create and activate a virtual environment.
2. Install the dependencies:

   ```powershell
   pip install -r requirement.txt
   ```

3. Create a `.env` file in the project directory:

   ```text
   NVIDIA_API_KEY=your_nvidia_api_key
   ```

4. Put `STATS.pdf` in the project directory.
5. Start the app:

   ```powershell
   streamlit run main.py
   ```

Do not commit `.env` or share your API key.
