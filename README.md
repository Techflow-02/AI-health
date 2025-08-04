🧠 AI HealthMate – Chronic Disease Monitoring Agent

AI HealthMate is an  AI-powered healthcare assistant  for monitoring  chronic diseases  such as Diabetes, Hypertension, and Heart Disease.  
It uses  IBM Watsonx.ai  and  Agentic AI  to provide:

-  Health Risk Predictions  (based on BP, sugar levels, etc.)
-   Personalized Diet Plans  (Veg & Non-Veg options)
-   Medication Recommendations 
-   Reminders  for medicines & diet
-   AI Chat Assistant  for patient-doctor interaction
-   Health Trends & Analytics  (visualized in Streamlit)

- Features
 -# Patient Dashboard
- Update daily health data (BP, sugar, heart rate)
- View doctor's advice in real-time
- Track health history with  interactive charts 
- AI-generated diet & medication recommendations
 -# Doctor Dashboard
- View & monitor patients
- Send advice directly to patients
- Review AI-predicted health risks
 -# Admin Dashboard
- Manage patients & doctors
- View overall statistics
 -Technology Stack
-  Frontend:  Streamlit (Python)
-  Backend:  SQLite (Local DB)
-  AI Engine:  IBM Watsonx.ai (Granite 3-3-8B Instruct)
-  Deployment:  IBM Cloud AI Service
-  Visualization:  Plotly, Pandas
-  Animation:  Custom HTML/CSS/JS inside Streamlit

 - 📂 Project Structure
main.py                  # Application entry point
backend/                 # Database setup & logic
frontend/                # All UI pages and components
── home.py             # Landing page
── login.py            # Login page
── signup.py           # Signup page
── patient\_dashboard.py # Patient dashboard
── doctor\_dashboard.py  # Doctor dashboard
── admin\_dashboard.py   # Admin dashboard
── utils.py             # Shared UI elements
requirements.txt          # Python dependencies
README.md                 # Project documentation
.streamlit/secrets.toml   # API keys & secrets

 -  Installation & Setup

1.  Clone the Repository   
bash
git clone https://github.com/your-username/ai-healthmate.git
cd ai-healthmate


2.  Install Dependencies 

`bash
pip install -r requirements.txt
    

3. Add Your Secrets 
Create :streamlit/secrets.toml` and add: toml
IBM_API_KEY = "your_ibm_api_key_here"
4.Run the Application 
  bash
streamlit run main.py
 5. Deployment on IBM Cloud
* Create a Watsonx.ai project on IBM Cloud
* Add the Granite 3-3-8B Instruct model
* Create and deploy your AI Service
* Use the generated API key in `.streamlit/secrets.toml`

    


