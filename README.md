# Rural Counsellor AI 🎓

An **IBM Granite-powered multilingual AI career counselling assistant** designed to empower rural youth in India with personalized career guidance, skill development pathways, government schemes, and employment opportunities—built using **IBM watsonx Orchestrate**.

---

## 🌟 Overview

Students in rural India often lack access to structured career counselling, awareness of emerging job markets, and guidance on government skilling initiatives. **Rural Counsellor AI** bridges this gap by acting as a friendly, patient, and intelligent mentor. Supporting **English, Hindi, and Hinglish**, it evaluates a student's educational qualifications, interests, skills, financial constraints, and location to provide realistic, actionable career guidance in simple language.

### Core Capabilities
* **Student Assessment:** Evaluates academic background, strengths, interests, location, and financial limitations without assuming access to expensive higher education.
* **Personalized Career Recommendations:** Suggests vocational, technical, academic, digital, agriculture-related, and entrepreneurship tracks tailored to rural and semi-urban opportunities.
* **Course & Skill Development:** Prioritizes free and affordable government-recognized training and credible learning platforms, complete with skill-gap analysis.
* **Government Schemes & Scholarships:** Guides students to official government schemes, scholarships, and skill initiatives based on eligibility criteria.
* **Structured Career Roadmaps:** Delivers step-by-step short-term, medium-term, and long-term plans alongside resume, interview, and apprenticeship guidance.

---

## 🧠 Counselling Workflow & Output Format

The agent follows a **7-Step Counselling Workflow**:
1. Understand the student's background.
2. Identify interests, strengths, and financial limitations.
3. Analyze suitable career opportunities.
4. Recommend relevant courses and skill development programs.
5. Identify potentially applicable government schemes and scholarships.
6. Prepare a personalized career roadmap.
7. Follow up for additional guidance (e.g., resume prep or interview tips).

Whenever delivering a complete career recommendation, the agent structures its response into **8 clear sections**:
1. **Student Profile Summary**
2. **Recommended Career Options**
3. **Required Qualifications and Skills**
4. **Recommended Courses and Training**
5. **Relevant Government Schemes and Scholarships**
6. **Skill Development Plan**
7. **Step-by-Step Career Roadmap**
8. **Recommended Next Actions**

---

## 🛠️ Tech Stack & Agent Configuration

* **Foundation Model:** IBM Granite
* **Orchestration Platform:** IBM watsonx Orchestrate (`agent.yaml`)
* **Supported Languages:** English, Hindi, Punjabi
* **Frontend:** HTML5 / CSS3 (`index.html`)
* **Containerization:** Docker (`Dockerfile`)

| Agent Setting | Value |
| :--- | :--- |
| **Agent Name** | Rural Counsellor AI |
| **Primary Purpose** | Career Counselling |
| **Target Audience** | Rural students and youth in India |
| **Tone** | Friendly, professional, and supportive |

---

## 📂 Project Structure

```text
Rural-Counsellor-AI/
├── agent.yaml        # IBM watsonx Orchestrate agent definition, workflow & instructions
├── index.html        # Web interface for interacting with the counsellor assistant
├── Dockerfile        # Container configuration for deploying the web frontend
└── README.md         # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
* An active **IBM Cloud / IBM watsonx Orchestrate** account with access to **IBM Granite** models.
* **IBM watsonx Orchestrate ADK** (Agent Development Kit) installed locally (for CLI deployment).
* **Docker** installed (for running the web interface locally).

### 1. Deploy the Agent in watsonx Orchestrate
You can import `agent.yaml` via the watsonx Orchestrate ADK CLI:

```bash
# Activate your watsonx Orchestrate environment
orchestrate env activate <your-environment-name>

# Import the Rural Counsellor AI agent
orchestrate agents import -f agent.yaml
```
*(Alternatively, you can create the agent directly in the watsonx Orchestrate **Agent Builder** UI using the configuration in `agent.yaml`.)*

### 2. Run the Web Interface with Docker
Build and run the frontend container locally:

```bash
# Build the Docker image
docker build -t rural-counsellor-ai .

# Run the container on port 8080
docker run -p 8080:80 rural-counsellor-ai
```
Open your browser and visit `http://localhost:8080`.

---

## 💬 Example Prompts

* **English:** *"I have completed Class 12 with Arts in a rural area and have a limited budget. What affordable, job-oriented courses and career options should I consider?"*
* **Hindi:** *"मैंने 10वीं पास की है और मुझे कंप्यूटर और मोबाइल रिपेयरिंग में रुचि है। मेरे लिए कौन से सरकारी कौशल विकास कोर्स उपलब्ध हैं?"*
* **Punjabi:** *"ਮੈਂ ਪੰਜਾਬ ਦੇ ਇੱਕ ਪਿੰਡ ਤੋਂ 12ਵੀਂ ਪਾਸ ਕੀਤੀ ਹੈ। ਮੈਨੂੰ ਖੇਤੀਬਾੜੀ ਅਤੇ ਤਕਨਾਲੋਜੀ ਨਾਲ ਜੁੜੇ ਵਧੀਆ ਕਰੀਅਰ ਅਤੇ ਸਰਕਾਰੀ ਸਕੀਮਾਂ ਬਾਰੇ ਦੱਸੋ।"*

---

## 🔮 Future Roadmap

* **Multi-Agent Collaboration:** Integrate specialized collaborator agents in watsonx Orchestrate—including a **Career Advisor**, **Course Finder**, and **Government Scheme Advisor**.
* **Live Tool Integration:** Connect verified APIs and knowledge bases for real-time scholarship deadlines, Skill India / PMKVY portals, and entry-level job listings.

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/Improvement`)
3. Commit your changes (`git commit -m 'Add Improvement'`)
4. Push to the branch (`git push origin feature/Improvement`)
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
