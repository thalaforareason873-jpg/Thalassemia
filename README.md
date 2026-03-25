# Thalassemia Prediction System
## Overview
This project predicts whether a person is **Normal, Carrier, or Patient** based on input data using a machine learning model.
It includes:
* Frontend (React)
* Backend (FastAPI)
* Machine Learning model (Logistic Regression)
## How to Run the Project
1. Train the Model
Go to the project folder and run:
cd ml_artifacts
python train_model.py
This will create:
* thalassemia_model.pkl
* metadata.pkl
2. Run Frontend
cd frontend
npm install
npm run dev
Frontend will run at:
http://localhost:8080
## How to Use
1. Open the frontend
2. Fill the assessment form
3. Click submit
4. The system sends data to backend
5. Model predicts result
6. Output is shown on screen
## API Endpoint
POST `/predict`
Example input:

{
  "age": 22,
  "sex": "male",
  "ethnicity": "south-asian",
  "familyHistory": "no",
  "parentsRelated": "no",
  "fatigue": "mild",
  "paleSkin": "none",
  "boneDeformities": "no",
  "slowGrowth": "no",
  "abdominalSwelling": "no",
  "breathlessness": "no",
  "anemiaHistory": "no",
  "frequentInfections": "no",
  "bloodTransfusions": "no",
  "ironIntake": "normal",
  "chronicIllness": "no"
}

## Checking Accuracy
Run:
python train_model.py
You will see:
* Accuracy
* Classification report
* Confusion matrix
