# Emotion Detection Application

## Project Name: oaqjp-final-project-emb-ai

### Description
This is the final project for the **IBM Developing AI Applications with Python and Flask** course on Coursera. The application uses the **Watson NLP Embeddable AI Library** to detect emotions in text input.

### Features
- Analyzes text to detect emotions: **anger**, **disgust**, **fear**, **joy**, and **sadness**
- Returns individual emotion scores along with the dominant emotion
- Built with Flask for the web interface
- Includes unit tests and error handling

### Project Structure
```
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── templates/
│   └── index.html
├── static/
│   └── mywebscript.js
├── server.py
├── test_emotion_detection.py
└── README.md
```

### Technologies Used
- Python 3
- Flask
- Watson NLP (Embeddable AI)
- Requests library
- unittest

### How to Run
1. Clone this repository
2. Install dependencies: `pip install flask requests`
3. Run the server: `python3 server.py`
4. Open your browser and navigate to `http://localhost:5000`

### Author
Argianto Rahartomo
