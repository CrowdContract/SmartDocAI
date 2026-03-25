#  SmartDocAI

**SmartDocAI** is an AI-powered document assistant designed to make information more accessible and interactive. It enables users to extract, summarize, and convert content from multiple formats (images, text, audio) into meaningful insights.

---

##  Features

-  **Image to Text (OCR)** – Extract text from images  
-  **Speech to Text** – Convert voice input into text  
-  **AI Summarization** – Generate concise summaries using LLMs  
-  **Text to Speech** – Convert text into audio for accessibility  
-  **Multi-format Support** – Works with text, images, and audio inputs  
-  **User-friendly Interface** – Built using Streamlit  

---

##  Tech Stack

**Frontend**
- Streamlit  

**Backend**
- Python  

**AI / ML**
- OpenAI / LLM APIs  
- Whisper (Speech-to-Text)  
- EasyOCR (Image-to-Text)  
- gTTS (Text-to-Speech)  

---

##  How It Works

1. Upload an image, audio file, or text  
2. Extract content using OCR or Speech Recognition  
3. Process the extracted data  
4. Generate AI-based summaries  
5. Convert output to speech (optional)  
6. Display results in an interactive UI  

---

##  Installation

```bash
# Clone the repository
git clone https://github.com/CrowdContract/SmartDocAI.git

# Navigate to project folder
cd SmartDocAI

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
