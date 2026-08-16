🚙 Car Safety & Evaluation System

Machine Learning Based Car Acceptability Prediction Using XGBoost

The Car Safety & Evaluation System is a machine-learning web application that evaluates the overall acceptability of a car based on its price, physical features, luggage capacity, and safety rating.

The application uses a trained XGBoost Classifier and provides predictions through a simple and interactive Gradio web interface.

🎯 What Does This Project Do?

The system takes 6 important car-related inputs:

💰 Buying Price

🔧 Maintenance Cost

🚪 Number of Doors

👥 Number of Persons

🧳 Luggage Boot Size

🛡️ Safety Rating

The trained XGBoost model analyzes these features and predicts the car's overall acceptability.

📊 Possible Predictions

Prediction

Meaning

🔴 Unacceptable (unacc)

Car is not considered acceptable

🟡 Acceptable (acc)

Car is acceptable

🟢 Good (good)

Car has a good evaluation

🟢 Very Good (vgood)

Car has a very good evaluation

🔄 How It Works

                    👤 User
                      │
                      ▼
             Enter Car Information
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
   💰 Price & Cost            🚗 Vehicle Features
        │                           │
        └─────────────┬─────────────┘
                      ▼
              🤖 XGBoost Classifier
                      │
                      ▼
           🚙 Car Acceptability Result
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
       Unacc         Acc      Good/VGood

✨ Features

🚙 Car acceptability prediction

🤖 XGBoost machine-learning model

🎨 Simple and interactive Gradio interface

📊 Six vehicle input features

⚡ Fast prediction

✅ Input validation

🛡️ Error handling for missing or invalid inputs

🌐 Ready for deployment on Render

📦 Trained model loaded using Joblib

💻 Easy to run locally

📱 Simple interface suitable for different screen sizes

🧠 Machine Learning Model

This project uses an XGBoost Classifier to classify cars into four acceptability categories.

The trained model is loaded from:

car_safety_model.pkl

Input Features

1. Buying Price
2. Maintenance Cost
3. Number of Doors
4. Number of Persons
5. Luggage Boot Size
6. Safety Rating

Output

Unacceptable
Acceptable
Good
Very Good

⚠️ Important: The input feature order must remain the same as the order used while training the model.

🛠️ Tech Stack

Category

Technology

Programming Language

Python

Machine Learning

XGBoost

Model Loading

Joblib

Web Interface

Gradio

Deployment

Render

Version Control

Git & GitHub

📁 Project Structure

CarSafetyPrediction/
│
├── app.py
├── car_safety_model.pkl
├── requirements.txt
└── README.md

⚙️ Installation

1️⃣ Clone the Repository

git clone https://github.com/yogeshsheoran01/carsafetyprediction.git

2️⃣ Enter the Project Directory

cd carsafetyprediction

3️⃣ Install Dependencies

pip install -r requirements.txt

If you don't have a requirements.txt:

pip install gradio joblib xgboost

▶️ Run Locally

python app.py

The Gradio application will start on the configured port.

Open the local Gradio URL displayed in the terminal.

🖥️ How to Use

Open the application.

Select the Buying Price.

Select the Maintenance Cost.

Select the Number of Doors.

Select the Number of Persons.

Select the Luggage Boot Size.

Select the Safety Rating.

Click Submit.

The system will display the predicted car acceptability category.

🧪 Example

Input

Buying Price: Medium
Maintenance Cost: Low
Number of Doors: 4
Number of Persons: More
Luggage Boot Size: Big
Safety Rating: High

Output

🚙 Evaluation Result

Car Safety Decision: Very Good (vgood)

The actual result depends on the trained XGBoost model.

🔐 Error Handling

The application handles:

Empty input fields

Invalid data types

Model loading failures

Prediction errors

Example:

❌ Please select an option for all input fields.

or:

❌ Model failed to load. Please check your .pkl file.

🌐 Deployment

The application is designed for deployment on Render.

It automatically reads the Render-provided PORT environment variable:

port = int(os.environ.get("PORT", 10000))

The Gradio server runs with:

interface.launch(
    server_name="0.0.0.0",
    server_port=port,
)

📌 Project Highlights

🤖 Machine Learning

Uses an XGBoost Classifier for multi-class car acceptability prediction.

🖥️ Interactive Interface

Gradio provides a simple interface for entering vehicle specifications and receiving predictions.

⚡ Fast Predictions

Once the model is loaded, predictions can be generated quickly.

🛡️ Robust Input Handling

The application validates inputs and handles model and prediction errors.

☁️ Deployment Ready

The project is configured for cloud deployment using Render.

💡 Why This Project?

Car evaluation depends on several factors such as price, maintenance cost, passenger capacity, luggage space, and safety.

This project demonstrates how Machine Learning can combine these factors to estimate the overall acceptability of a vehicle and expose the trained model through an easy-to-use web application.

🚀 Future Improvements

📊 Display prediction probabilities

📈 Add model performance metrics

📉 Add feature importance visualization

📋 Generate detailed evaluation reports

💾 Allow users to download prediction results

📱 Improve mobile UI

🗃️ Add prediction history

🤖 Compare XGBoost with Random Forest, Decision Tree, and KNN

🔄 Add automatic model retraining

📊 Add interactive data visualization

🌐 Add multilingual support

🧠 Add explainable AI for prediction reasoning

📚 Learning Outcomes

This project demonstrates:

Machine Learning classification

XGBoost

Model training and prediction

Feature encoding

Model serialization using Joblib

Python programming

Gradio web applications

Input validation

Error handling

ML model deployment

Git and GitHub

Cloud deployment using Render

👨‍💻 Developer

Yogesh Sheoran

Computer Science & Engineering Student
Panipat Institute of Engineering and Technology (PIET)

GitHub:
https://github.com/yogeshsheoran01

LinkedIn:
https://www.linkedin.com/in/yogesh-sheoran-b02428324/

🔗 Project Links

💻 GitHub Repository

https://github.com/yogeshsheoran01/carsafetyprediction

🌐 Live Application

The application can be deployed using Render or another compatible cloud platform.

📜 License

This project is available for educational and learning purposes.

You are welcome to use, modify, and improve the project for learning and experimentation.

⭐ Support

If you find this project useful:

⭐ Give the repository a star

🍴 Fork the repository

🐛 Report issues

💡 Suggest improvements

🤝 Contribute to the project

🙌 Acknowledgement

This project was developed as a practical Machine Learning and deployment project to demonstrate how a trained classification model can be integrated into an interactive web application.

🚙 Machine Learning + Vehicle Features = Smarter Car Acceptability Evaluation 🤖

⭐ If you like this project, don't forget to star the repository! ⭐
