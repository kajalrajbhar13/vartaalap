# Vartaalap Chatbot

A simple Streamlit-based chatbot frontend that communicates with the Sarvam AI API.  

## Setup

1. **Create a Python environment** (venv, conda, etc.) and activate it.
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Obtain your Sarvam AI API key** and set it as an environment variable:
   - Windows (PowerShell):
     ```powershell
     $env:SARVAM_API_KEY="your_api_key_here"
     ```
   - macOS/Linux (bash):
     ```bash
     export SARVAM_API_KEY="your_api_key_here"
     ```

4. **Run the app**:
   ```bash
   streamlit run app.py
   ```

## Usage

- Type a message in the input box and hit **Send**.
- The conversation history will be shown above.

## Deployment

You can deploy this app on [Streamlit Cloud](https://streamlit.io/cloud) or any platform that supports Streamlit.
Make sure to configure the `SARVAM_API_KEY` in the deployment environment.

