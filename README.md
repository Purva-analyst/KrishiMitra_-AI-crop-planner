🌿 Krisimitra – AI Crop Planner
🤖 Smart Farming Assistant for Every Farmer

Krisimitra (कृषिमित्र) is an AI-powered multilingual crop planner that helps farmers choose the best crop to grow based on soil, temperature, rainfall, and soil type.
It’s built to make agriculture simpler, smarter, and more profitable — all in a language farmers understand.

🚜 Key Features

🌾 AI-based Crop Recommendation using Decision Tree ML model

💰 Profit Estimation (₹ per acre)

📅 Best Sowing Time Suggestions

🌦️ Inputs: Soil pH, Rainfall, Temperature, Soil Type

🗣️ Multilingual Support: English, Hindi, Gujarati

🔊 Voice Output in the selected local language (via gTTS)

🎨 Simple and farmer-friendly interface using Gradio

⚙️ Tech Stack
| Component        | Technology                              |
| ---------------- | --------------------------------------- |
| Machine Learning | Scikit-learn (Decision Tree Classifier) |
| Interface        | Gradio                                  |
| Voice Output     | gTTS                                    |
| Database         | SQLite                                  |
| Dataset          | Synthetic (Soil, Weather & Profit Data) |
| Platform         | Google Colab / Hugging Face Spaces      |


🧠 How It Works
Farmer Inputs → Soil pH, Rainfall, Temp, Soil Type  
           ↓  
ML Model Predicts → Best Crop  
           ↓  
Output → Crop Name + Profit + Sowing Time + Voice Output

🌍 Supported Languages

English

Hindi

Gujarati
(Expandable to Marathi, Telugu, Tamil, etc.)

💡 Example Output
🌾 Recommended Crop: Rice
💰 Expected Profit: ₹35,000 per acre
📅 Sowing Period: June – August
🔊 Voice Output: "आपके लिए सबसे अच्छा फसल धान है!"

🚀 How to Run

Clone Repository

git clone https://github.com/your-username/Krisimitra-AI-Crop-Planner.git
cd Krisimitra-AI-Crop-Planner


Install Dependencies

pip install -r requirements.txt


Run App

python app.py


or open the Google Colab link directly to launch the Gradio interface.

🔮 Future Enhancements

🌦️ Live weather data integration

🌍 Support for more regional languages

📱 Android app version for offline use

📊 Dynamic market price–based profit prediction

🌱 Impact

Krisimitra empowers farmers to make data-driven farming decisions, reduce risk, and increase profit —
bridging the gap between technology and agriculture in the most natural way possible.

🧩 References

Smart India Hackathon Problem Statement (SIH25030)

Indian Agriculture Soil & Weather Data

FAO Crop Reports

scikit-learn & Gradio Documentation
