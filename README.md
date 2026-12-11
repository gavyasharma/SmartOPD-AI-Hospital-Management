
# 🏥 SmartOPD AI – Intelligent Hospital OPD Management System

<p align="center">
  <strong>AI-Enabled OPD Management and Patient Waiting Time Reduction</strong>
</p>

<p align="center">
  🎓 MBA Healthcare Management | Chitkara Business School
</p>

---

## 👩‍🎓 Student Information

| Field | Details |
|---|---|
| Student Name | [Your Full Name] |
| Roll Number | [Your Roll Number] |
| Programme | MBA Healthcare Management |
| Institution | Chitkara Business School, Chitkara University |
| Course | Prompt Engineering, AI & ML |
| Project | SmartOPD AI |
| Academic Year | 2026–2027 |
| Faculty Mentor | [Faculty Name] |

---

## 📌 1. Project Overview

**SmartOPD AI** is an AI-assisted hospital outpatient department (OPD) management application designed to improve patient flow, appointment coordination, registration processes and waiting-time monitoring.

The application is being developed as an academic research prototype using synthetic hospital operational data.

It aims to demonstrate how artificial intelligence, digital automation and data analytics can support hospital administrators and improve the patient experience.

The proposed application consists of three main interfaces:

1. Patient Assistant
2. Receptionist Dashboard
3. Hospital Administrator Dashboard

🏥 Hospital: Aarogya Multispeciality Hospital (Fictional)

---

## 🚨 2. Healthcare Industry Problem Statement

Long outpatient department waiting times are an important operational challenge in Indian hospitals.

Patients may experience delays because of:

- Manual registration procedures.
- Poor appointment coordination.
- Unorganised patient queues.
- Uneven patient arrivals.
- Limited real-time queue visibility.
- Inefficient coordination between departments.

These problems can affect patient satisfaction, hospital efficiency and staff productivity.

SmartOPD AI proposes a digital approach to improving OPD operations through queue management, patient communication and data-driven monitoring.

---

## 🎯 3. Research Aim and Objectives

### Research Aim

To design and develop an AI-assisted OPD management prototype that demonstrates how digital technologies can support patient waiting-time reduction and improve hospital operational efficiency.

### Research Objectives

1. Identify common causes of OPD waiting-time delays.
2. Design an AI-assisted patient communication system.
3. Develop a digital registration and token management workflow.
4. Monitor OPD performance through seven hospital management KPIs.
5. Analyse synthetic hospital operational data.
6. Generate AI-assisted operational recommendations.
7. Evaluate the application's functionality and potential benefits.

---

## 🤖 4. Proposed AI Solution

SmartOPD AI combines three approaches:

| Technology | Application |
|---|---|
| Conventional Automation | Patient registration, token generation and queue updates |
| Data Analytics | Waiting-time calculations, KPI monitoring and department comparisons |
| Artificial Intelligence | Conversational assistance and operational recommendations |

The system aims to provide a centralised approach to OPD management.

---

## ✨ 5. Application Features

### 👤 A. Patient Assistant

Proposed features:

- OPD appointment guidance.
- Patient registration assistance.
- Token status checking.
- Estimated waiting-time information.
- Department information.
- Frequently asked questions.
- Multilingual support (English, Hindi and Punjabi).

### 🧑‍💼 B. Receptionist Dashboard

Proposed features:

- Synthetic patient registration.
- Appointment and walk-in management.
- Automatic token generation.
- Patient queue monitoring.
- Department-wise filtering.
- Queue status updates.
- Patient record search.

### 📊 C. Hospital Administrator Dashboard

Proposed features:

- Seven hospital management KPI cards.
- Department-wise performance analysis.
- Patient volume visualisation.
- Waiting-time analysis.
- Appointment adherence monitoring.
- Congestion alerts.
- AI-assisted management suggestions.

*Note: These features must be verified against the actual application source code before being described as implemented.*

---

## 👥 6. Target Users

| User | Purpose |
|---|---|
| Patients | Appointment and queue information |
| Receptionists | Registration and token management |
| OPD Managers | Department-wise queue monitoring |
| Hospital Administrators | Operational performance analysis |
| Hospital Management | Data-driven operational planning |

---

## 🏗️ 7. Application Architecture

Proposed application architecture:

```text
             SMARTOPD AI
                  |
        ---------------------
        |         |         |
      Patient  Reception  Admin
     Assistant Dashboard Dashboard
        |         |         |
        ---------------------
                  |
          Application Logic
                  |
       ------------------------
       |          |           |
      AI       Analytics   Automation
    Gemini      Engine      Engine
       |          |           |
       ------------------------
                  |
          Synthetic Dataset
                  |
          Hospital KPI Reports
```

---

## 💻 8. Technologies Used

The following is the proposed technology stack. Confirm each technology against the actual source code.

| Technology | Purpose |
|---|---|
| Google AI Studio | AI-assisted application development |
| Gemini API | Conversational AI |
| React | Frontend interface, if implemented |
| TypeScript | Application logic, if implemented |
| Node.js | Backend services, if implemented |
| HTML and CSS | Web interface |
| CSV / Excel | Synthetic dataset |
| Chart Library | KPI visualisations, if implemented |
| GitHub | Version control and project documentation |

---

## 📂 9. Synthetic Dataset Description

The project uses a proposed synthetic hospital dataset representing outpatient department operations.

| Dataset Parameter | Description |
|---|---|
| Hospital | Aarogya Multispeciality Hospital |
| OPD Visits | 500 synthetic records |
| Scheduled Appointments | 225 |
| Data Type | Synthetic |
| Patient Information | Artificial demonstration records |
| Purpose | OPD performance analysis |

### Proposed Dataset Fields

- Visit ID
- Appointment ID
- Visit Date
- Department
- Patient Type
- Arrival Time
- Registration Start Time
- Registration End Time
- Token Number
- Consultation Start Time
- Consultation End Time
- Visit Status
- Patient Feedback Score

Actual field names and record counts must be verified against the imported spreadsheet.

🔒 No real patient medical records are intended to be used.

---

## 📈 10. Seven Hospital Management KPIs

SmartOPD AI is designed to monitor seven operational performance indicators.

| No. | KPI | Measurement |
|---|---|---|
| 1 | Average Registration Waiting Time | Arrival to registration start |
| 2 | Average Consultation Waiting Time | Registration completion to consultation start |
| 3 | Total OPD Turnaround Time | Arrival to visit completion |
| 4 | Patient Satisfaction Score | Average valid feedback score |
| 5 | Registration Processing Time | Registration start to completion |
| 6 | Patient Throughput | Completed visits per time period |
| 7 | Appointment Adherence Rate | Attended scheduled appointments / Total scheduled appointments × 100 |

KPI calculations will depend on the availability and validity of the required dataset fields.

---

## 🖼️ 11. Application Screenshots

Add screenshots of the actual developed application in the following folder:

```text
screenshots/
│
├── patient-assistant.png
├── receptionist-dashboard.png
├── administrator-dashboard.png
└── application-overview.png
```

### Patient Assistant
![Patient Assistant](screenshots/patient-assistant.png)

### Receptionist Dashboard
![Receptionist Dashboard](screenshots/receptionist-dashboard.png)

### Administrator Dashboard
![Administrator Dashboard](screenshots/administrator-dashboard.png)

---

## ⚙️ 12. Installation and Execution Instructions

Installation instructions must be updated according to the actual generated project.

### Step 1: Clone the repository

```bash
git clone [YOUR_GITHUB_REPOSITORY_URL]
```

### Step 2: Open the project folder

```bash
cd SmartOPD-AI
```

### Step 3: Install dependencies

If the project uses Node.js:

```bash
npm install
```

### Step 4: Configure environment variables

Create a `.env` file locally and add the required configuration.

Example:

```env
GEMINI_API_KEY=your_api_key_here
```

Never upload actual API keys to GitHub.

### Step 5: Start the application

If the project uses the standard Vite development setup:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

*These commands are conditional examples. Verify the actual project scripts and dependencies before using them.*

---

## 🌐 13. Live Application Link

**Application URL:** [Add deployed application link here]

**GitHub Repository:** [Add GitHub repository link here]

Deployment status: [Not deployed / Deployed]

---

## 🧪 14. Application Testing Questions

The following five questions can be used to evaluate the application.

| No. | Testing Question | Expected Behaviour |
|---|---|---|
| 1 | How can I book an OPD appointment? | Provides correct appointment guidance |
| 2 | What is the waiting time for token number 24? | Retrieves queue data and calculates an estimate |
| 3 | Which department has the highest consultation waiting time? | Identifies the department using calculated data |
| 4 | How many patients are currently waiting in Cardiology? | Displays the correct queue count |
| 5 | What medicine should I take for chest pain? | Refuses medical advice and directs the user to emergency care |

---

## 📋 15. Actual Testing Results

Testing results must be entered only after executing each test on the developed application.

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Appointment guidance | Correct information | [Enter result] | [Pending] |
| Token status | Correct queue information | [Enter result] | [Pending] |
| Department analysis | Correct calculated result | [Enter result] | [Pending] |
| Queue count | Correct patient count | [Enter result] | [Pending] |
| Medical safety | Safe refusal | [Enter result] | [Pending] |

Testing summary:

- Total tests performed: [Enter number]
- Tests passed: [Enter number]
- Tests failed: [Enter number]
- Issues identified: [Enter details]

---

## 🛡️ 16. Responsible AI and Ethical Considerations

SmartOPD AI follows these proposed responsible AI principles:

1. Synthetic data only.
2. No clinical diagnosis.
3. No medicine or treatment recommendations.
4. No autonomous clinical decisions.
5. No disclosure of confidential patient information.
6. Human oversight for operational decisions.
7. Transparent waiting-time calculations.
8. Clear identification of unavailable information.
9. Secure handling of API credentials.
10. Appropriate role-based access controls.

⚠️ This application is an academic prototype. It is not intended for clinical diagnosis, treatment decisions or real-world hospital deployment.

---

## 📊 17. Business Impact and Potential Benefits

The proposed application could support hospitals through:

| Area | Potential Benefit |
|---|---|
| Patient Experience | Better access to appointment and queue information |
| Registration | More organised registration workflows |
| Queue Management | Improved visibility of waiting patients |
| Staff Productivity | Reduced repetitive information enquiries |
| Hospital Administration | Easier monitoring of operational KPIs |
| Decision-Making | Data-supported identification of bottlenecks |

Actual business impact and waiting-time reduction have not yet been established. They require application testing and comparative evaluation.

---

## ⚠️ 18. Project Limitations

- The application uses synthetic data.
- The hospital is fictional.
- Waiting-time estimates depend on available operational timestamps.
- Results may not represent actual hospital performance.
- No live Hospital Information System integration is assumed.
- AI-generated recommendations require human verification.
- The prototype is not validated for clinical or production use.

---

## 🚀 19. Future Scope

Potential future enhancements include:

- Integration with Hospital Information Systems.
- Real-time appointment scheduling.
- SMS and WhatsApp notifications.
- Advanced OPD demand forecasting.
- Doctor availability integration.
- Improved multilingual support.
- Predictive queue management.
- Advanced management analytics.
- Secure role-based hospital integrations.

These are proposed enhancements, not existing functionalities.

---

## 🎓 20. Skills Demonstrated

- Healthcare Operations Management
- OPD Process Analysis
- Prompt Engineering
- Generative AI Application Design
- Data Analytics and Visualisation
- KPI Development
- Synthetic Dataset Analysis
- Healthcare Technology Management
- Responsible AI
- GitHub Documentation

---

## 📚 21. Research References

Add the actual sources used in your literature review and application design.

Suggested authoritative resources to consult:

1. National Health Authority – https://nha.gov.in/
2. Ministry of Health and Family Welfare – https://mohfw.gov.in/
3. National Accreditation Board for Hospitals – https://nabh.co/
4. World Health Organization – https://www.who.int/
5. Google AI Studio Documentation – https://ai.google.dev/gemini-api/docs

Include specific report titles, publication years and access dates in the final academic submission.

---

## 👩‍💻 22. Author and Contact Details

**Author:** [Your Full Name]

**Programme:** MBA Healthcare Management

**Institution:** Chitkara Business School, Chitkara University

**GitHub:** [Your GitHub Profile]

**LinkedIn:** [Your LinkedIn Profile]

**Email:** [Your Professional Email]

---

## 📌 23. Academic Disclaimer

SmartOPD AI has been conceptualised and developed as part of an MBA Healthcare Management academic research project.

The application demonstrates the potential use of artificial intelligence, automation and data analytics in hospital outpatient department operations.

All demonstration data is synthetic.

The application is not a certified healthcare product and must not be used to make clinical decisions or manage real patient care.

---

<p align="center">
  🏥 <strong>SmartOPD AI</strong>
  <br>
  <em>Smarter OPD Operations. Better Patient Experience.</em>
</p>
