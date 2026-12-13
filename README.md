# Codomax Module 05 – AI Study Assistant

A beginner-friendly AI-powered study assistant built with Python, Google Colab, and the Gemini API.

## Features
- Ask study questions in plain English.
- Request simple explanations of difficult topics.
- Generate short revision notes and practice questions.
- Keeps the API key in Google Colab Secrets rather than in source code.

## Run in Google Colab
1. Upload/open `AI_Study_Assistant.ipynb` in Google Colab.
2. In Google AI Studio, create a Gemini API key.
3. In Colab, open **Secrets** (key icon), add a secret named `GEMINI_API_KEY`, paste the key as its value, and enable notebook access.
4. Run the notebook cells from top to bottom.
5. Type a question when prompted.

## Important security note
Never commit your API key to GitHub, paste it into notebook code, or share it in screenshots. If a key is exposed, revoke it in Google AI Studio and create a replacement.

## Technology
- Python
- Google Gen AI Python SDK (`google-genai`)
- Gemini API
- Google Colab

## Example prompts
- Explain machine learning in simple words with an example.
- Give me five revision questions about Python loops.
- Summarize supervised and unsupervised learning.
