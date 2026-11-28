
🧠 Mental Health Score Predictor
A machine learning-based web application that predicts a student's
mental health score using lifestyle, academic, and digital behavior
patterns. The application combines a trained ML model with a FastAPI
backend and a responsive web interface.
Note: This project is intended for educational and informational
purposes only. It is not a medical tool, clinical assessment, or
substitute for professional mental health advice.

📌 Project Overview
The Mental Health Score Predictor estimates a mental health score on
a scale of 0 to 10 based on information such as screen time, daily
phone unlocks, study hours, physical activity, sleep duration, and
perceived stress level.

Users enter their details through a web form. The frontend sends the
information to a FastAPI endpoint, which uses a pre-trained machine
learning model to generate a prediction.
✨ Features
- Predicts a mental health score from 0 to 10.
- Collects student profile, academic, social media, and lifestyle
  information.
- Uses a pre-trained machine learning model.
- Provides a FastAPI REST API for predictions.
- Includes a web interface built with HTML, CSS, and JavaScript.
- Validates user inputs before sending prediction requests.
- Displays the prediction through a visual score gauge.
🛠️ Tech Stack
  Area                   Technologies
  Programming language   Python
Machine learning       Scikit-learn
Data processing        Pandas
Model serialization    Joblib
Backend                FastAPI, Pydantic
Frontend               HTML, CSS, JavaScript
API server             Uvicorn
📂 Project Structure
Mental-Health-Score-Predictor/
│
├── ML_Project.ipynb
├── Mental_Health_Model.pkl
├── Student Social Media And Mental Health Impact.csv
├── main.py
├── requirements.txt
├── index.html
├── style.css
├── script.js
└── README.md
  File                                                  Description
  ML_Project.ipynb                                    Notebook containing the machine
learning workflow.

  Mental_Health_Model.pkl                             Saved, trained machine learning
model.

  Student Social Media And Mental Health Impact.csv   Dataset used for the project.

  main.py                                             FastAPI backend and prediction
endpoint.

  requirements.txt                                    Python dependencies.

  index.html                                          Web application structure and input
form.

  style.css                                           Frontend styling.
script.js                                           Form validation, API requests, and
result display.
📊 Prediction Inputs
The application collects the following information:

  Input                 Description
  Age                   Student's age (10--100)
Gender                Male or Female
Country               Student's country
Academic Level        High School, Undergraduate, or Graduate
Most Used Platform    Social media or communication platform
Purpose of Use        Networking, Education, Entertainment, or News
Average Daily Usage   Daily screen time in hours
Daily Unlocks         Number of phone unlocks per day
Study Hours           Daily study duration
Physical Activity     Daily physical activity duration
Sleep Hours           Average sleep per night
Stress Level          Low, Medium, High, or Very High
⚙️ Installation and Setup
1. Clone the repository
git clone https://github.com/nidhijangde09/Mental-Health-Score-Predictor.git
cd Mental-Health-Score-Predictor
2. Create a virtual environment
python -m venv venv
Activate it:

Windows
venv\Scripts\activate
macOS / Linux
source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Start the FastAPI backend
Make sure Mental_Health_Model.pkl is present in the project root, then
run:
uvicorn main:app --reload
The local API will be available at:
http://127.0.0.1:8000
Interactive API documentation:
http://127.0.0.1:8000/docs
5. Configure the frontend API URL
The current script.js is configured to use the deployed API:
const API_BASE = "https://mansik-santulan-score.onrender.com";
To use your local backend instead, change it to:
const API_BASE = "http://127.0.0.1:8000";
6. Run the frontend
Open index.html in your browser, or serve the project directory using
a local static server:
python -m http.server 5500
Then visit:
http://127.0.0.1:5500
Keep the backend running while using the frontend.
🔌 API Documentation
Base URL
Local development:
http://127.0.0.1:8000
Health / welcome endpoint
GET /
Predict mental health score
POST /predict
Example request body
{
  "age": 21,
  "gender": "Female",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 5.5,
  "daily_unlocks": 60,
  "study_hours": 4,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": "Medium"
}
Example response
{
  "predicted_mental_health_score": 6.78
}
The response value above is illustrative; actual predictions depend on
the supplied input and trained model.
🧪 Model Workflow
The repository includes a Jupyter Notebook and a serialized model. The
application workflow is:
1. Load and explore the student social media and mental health dataset.
2. Prepare the data for machine learning.
3. Train a machine learning model.
4. Save the trained model as Mental_Health_Model.pkl.
5. Load the saved model in the FastAPI application.
6. Receive and validate user input.
7. Prepare the input features and generate a prediction.
8. Return the predicted score to the frontend.
For the exact preprocessing steps, algorithm, and evaluation metrics,
refer to ML_Project.ipynb.
📈 Understanding the Score
The frontend groups the predicted score into three descriptive bands:

  Score range    Display label
  Below 4        Strained
4 to below 7   Balanced
7 to 10        Strong

These are application-defined labels for displaying the model output.
They are not clinical categories or diagnoses.
🚀 Future Improvements
- Add model performance metrics and validation results.
- Improve model explainability and feature importance reporting.
- Add more comprehensive input validation.
- Improve accessibility and mobile responsiveness.
- Add automated tests for the API and frontend.
- Improve privacy and security practices for handling user data.
⚠️ Disclaimer
This project provides an experimental machine learning prediction based
on the information entered by a user. A predicted score does not
establish, diagnose, or measure a mental health condition. Predictions
may be inaccurate or biased and should not be used to make medical or
personal decisions.

If you are experiencing mental health difficulties, consider speaking
with a qualified mental health professional or someone you trust.
👩‍💻 Author
Nidhi Jangde

GitHub: @nidhijangde09
⭐ Support
If you find this project useful, consider giving the repository a star
on GitHub!
