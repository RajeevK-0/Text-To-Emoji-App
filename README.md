# Social-Media-Emoji-Predictor 💬➡️😄

A Streamlit web application that uses a deep learning BiLSTM model to predict the most relevant emojis for your social media posts or text messages. Simply type your sentence, and the app returns the top 5 emoji predictions along with their confidence scores.

## Live Demo
Test out the application live here: **[Social-Media-Emoji-Predictor Live Demo](social-media-emoji-app.streamlit.app)** 

## Features

*   **Deep Learning Powered:** Uses a Bidirectional LSTM (BiLSTM) model built with Keras and TensorFlow.
*   **Top-5 Predictions:** Calculates and displays the top 5 most likely emojis for your input alongside percentage-based confidence metrics.
*   **Conversational Interface:** Maintains a chat history using Streamlit's session state so you can review previous inputs and predictions.
*   **Real-time Processing:** Cleans (RegEx), tokenizes, and pads text sequences on the fly for immediate model inference.

## Tech Stack

*   **UI Framework:** Streamlit
*   **Machine Learning:** TensorFlow, Keras
*   **Data Processing:** NumPy, Pickle

## Prerequisites

Before running the application, ensure you have the trained machine learning files placed in an `MlArtifacts/` directory at the root of the project:
*   `MlArtifacts/tokenizer.pkl`: The fitted tokenizer object used during model training.
*   `MlArtifacts/emojiBiLSTM.keras`: The trained BiLSTM model file.

## Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/RajeevK-0/Post-To-Emoji-App](https://github.com/RajeevK-0/Post-To-Emoji-App)
    cd Post-To-Emoji-App
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use: venv\Scripts\activate
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Streamlit application:**
    ```bash
    streamlit run main.py
    ```

5.  **Access the app:**
    Open your web browser and navigate to `http://localhost:8501`.

## Supported Emojis

The model is currently trained to classify text into one of the following 20 emojis:
❤️, 😍, 😂, 💕, 🔥, 😊, 😎, ✨, 💙, 😘, 📷, 🌏, ☀️, 💜, 😉, 💯, 😁, 🎄, 📸, 😜