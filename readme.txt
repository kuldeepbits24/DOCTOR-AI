# J-Doc: AI-Enabled Medical Consultant and Management System

Welcome to **J-Doc**, an AI-powered medical consultant platform designed to enhance healthcare efficiency, accessibility, and quality. With J-Doc, patients can access medical consultation anytime, anywhere, through an AI-enabled virtual doctor, and doctors can streamline their workflow, focusing on finalizing diagnoses and treatment plans. Senior doctors verify final prescriptions, adding a layer of reliability to AI recommendations, optimizing their efficiency, and reducing administrative overhead.

---

## Features and Benefits of J-Doc

### **Key Features**
1. **24/7 AI Doctor**: AI-driven consultations available at all times for immediate support, ensuring that patients don't have to wait.
2. **Remote Consultation**: Patients can access expert medical advice from the comfort of their homes, ideal for telehealth services.
3. **Doctor Efficiency**: Automates preliminary consultations, allowing doctors to focus on critical cases, improving healthcare quality and reach.
4. **Admin Controls**: Facilitates management of doctors, patients, appointments, and billing, streamlining administrative functions.
5. **User-Friendly Interfaces**: Distinct, role-based dashboards for admins, doctors, and patients.

### **Unique Selling Proposition (USP)**
With AI-powered tools like the **Junior Doctor Chatbot**, J-Doc revolutionizes healthcare management by integrating Large Language Models (LLMs) for:
- **Symptom Analysis**: Quickly identifies symptoms to provide a list of possible conditions.
- **Disease Diagnosis**: Diagnoses potential diseases based on reported symptoms.
- **Medication & Test Recommendations**: Recommends relevant tests and treatments, verified by senior doctors for accuracy.

By handling initial patient queries and data collection, the LLM reduces time spent on basic diagnostics, allowing healthcare professionals to concentrate on complex cases, ultimately improving patient outcomes and doctor productivity.

---

## Application Screenshots

### Homepage
![Homepage Screenshot](static/screenshots/dashboard.png)

### AI-Powered J-Doc Chatbot
![Jdoc AI Chatbot](static/screenshots/ai_doctor_chat.png)

### Admin Dashboard
![Admin Dashboard](static/screenshots/admin_dashboard.png)

### Prescription
![Prescription Screenshot](static/screenshots/prescription.png)

### Doctor Dashboard
![Doctor Dashboard](static/screenshots/doctor_dashboard.png)

---

## Application Flow

1. **Patient Interaction**: Patients start by chatting with the AI-powered chatbot, which collects relevant information.
2. **AI Consultation**: The chatbot processes the data and provides preliminary recommendations.
3. **Doctor Review**: Senior doctors review AI recommendations, finalize the diagnosis, and create a treatment plan.
4. **Patient Access**: Patients can view their personalized diagnosis and treatment in the prescription tab.

---

## Key Functionalities

### **AI-Powered Junior Doc Chatbot**
- **Symptom Checker**: Identifies and lists potential conditions based on symptoms.
- **Disease Diagnosis**: Diagnoses conditions, verified by the doctor for accuracy.
- **Medicine Recommendation**: Suggests treatments, verified by senior doctors.
- **Medical Test Recommendations**: Recommends necessary tests for further diagnosis.

### **Admin Dashboard**
- **User Management**: Register, view, approve/reject doctors and patients.
- **Appointment Management**: Approve or reject patient-booked appointments.
- **Billing**: Generate, view, and download invoices based on treatment costs.

### **Doctor Dashboard**
- **Patient Management**: View assigned patients' details, including symptoms and contact info.
- **Appointment Management**: Track and manage appointments booked by admin.
- **Job Application**: Apply for a hospital position with approval required by admin.

### **Patient Dashboard**
- **Doctor Details**: View assigned doctors' profiles, including specialization and contact information.
- **Appointment Scheduling**: Request appointments with approval required by admin.
- **Billing Access**: View and download invoices upon discharge.

---

## How to Run This Project

### **Prerequisites**
- Python 3.9 or Conda environment.
- Docker installed on the system.

### **Setup Instructions**
1. **Clone or Download the Project**:
   - Download and extract the project zip file.

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Start Ollama Docker Container**:
   - To deploy the Large Language Model (LLM) using Ollama's dockerized setup, run below commands one by one:
   ```bash
   docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
   docker cp sem/final_project/Jdoc-AI-Medical-Consultant/llm/jdoc_modelfile ollama:/root/.ollama/
   docker exec -it ollama ollama create mymodel -f /root/.ollama/jdoc_modelfile
   ```

4. **Database Setup**:
   - From the project directory, initialize the database:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py runserver
   ```

5. **Run the Server**:
   ```bash
   python manage.py runserver
   ```

6. **Access the Application**:
   - Open your browser and navigate to [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

---

## Technical Stack

- **Backend**: Django
- **Frontend**: HTML, CSS, JavaScript
- **Database**: SQLite
- **API Architecture**: REST API
- **LLM Deployment**: Ollama Dockerized Service
- **Model Used**: llama3.1 for AI chat functionality

---

## About the Developers

**Group 11 - SEM Project**  
- **Rohit Singhee**
- **Kuldeep Chaudhary**
- **Shreedhar Soni**
- **Anmol Sharma**

J-Doc is the result of collaborative development by passionate individuals aiming to make healthcare accessible, efficient, and innovative.


brew install ollama
ollama serve
ollama create jdoc -f /Users/kuldeepchaudhary/Documents/IR/IR\ PROJECT-2/Jdoc-AI-Medical-Consultant-master-main/llm/jdoc_modelfile


if ollama is not running weel then run this command in env  (*CHANGE THE PATHS OF FILES ACCORDINGLY**). 
use python 11 only 
ans cgi is not there for python13



J-Doc: AI-Powered Medical Consultant Platform
J-Doc is an AI-driven healthcare platform designed to make medical consultation more accessible, efficient, and reliable. It combines AI-based preliminary diagnosis with doctor verification, ensuring accuracy while reducing administrative burden.
🚀 Key Features
24/7 AI Doctor – Symptom checking, disease diagnosis, treatment suggestions, and test recommendations.
Remote Consultation – Patients access expert advice from home.
Role-Based Dashboards:
Admin – Manage users, appointments, and billing.
Doctor – Patient records, appointment tracking, job applications.
Patient – Doctor details, appointment scheduling, invoices.
Efficiency Boost – Automates routine consultations so doctors can focus on critical cases.
💡 Motivation
Need for quick, reliable medical access.
Handling the growing complexity of medical data.
Improving healthcare delivery efficiency.
Supporting data-driven decisions for better outcomes.
📌 Use Cases
Patients – Symptom-based search, provider discovery, prescriptions & treatment info.
Doctors – AI-assisted diagnosis, easy access to patient history, faster information retrieval.
Administrators – Simplified records management, scheduling, billing, and resource optimization.
🌍 Impact
J-Doc enhances healthcare by offering faster consultations, smarter workflows, and improved accessibility, ultimately leading to better patient outcomes and a streamlined healthcare ecosystem.
