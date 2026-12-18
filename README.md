# JOB SKILL DECODER

### Decode Your Dream Job. Discover the Skills. Build Your Future.

JOB SKILL DECODER is an AI-powered career guidance web application designed for college students, fresh graduates, and early-career applicants.

It helps users understand job descriptions, identify required skills, distinguish mandatory and preferred qualifications, and create a structured learning roadmap to prepare for their dream jobs.

## 🚀 Key Features

- **Job Description Analyzer:** Paste any job or internship description for analysis.
- **Plain-English Role Overview:** Understand the job title, company, experience level, job type, and responsibilities.
- **Top 5 Priority Skills:** Discover which skills you should learn first.
- **Technical Skills Breakdown:** Categorizes programming languages, frameworks, libraries, tools, and technologies.
- **Soft Skills Analysis:** Identifies communication, teamwork, problem-solving, and other soft skills supported by the job description.
- **Qualifications & Eligibility:** Separates mandatory and preferred qualifications, education, and certifications.
- **3-Level Learning Roadmap:**
  - Level 1: Beginner
  - Level 2: Intermediate
  - Level 3: Advanced
- **Interactive Progress Checklist:** Track learning progress with a live progress bar.
- **Local Storage:** Saves completed milestones in the browser.
- **PDF Report Download:** Download your personalized job analysis and learning roadmap.
- **Demo Mode:** Test the application without an API key.

## 🛠️ Tech Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Node.js
- Express.js

**Additional Technologies**
- Browser LocalStorage
- PDF Generation
- OpenAI API (optional, if configured)

**Deployment**
- Render

## 📁 Project Structure

```text
job-skill-decoder/
│
├── public/
│   ├── app.js
│   ├── index.html
│   └── styles.css
│
├── .env.example
├── .gitignore
├── package.json
├── render.yaml
├── server.js
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/job-skill-decoder.git
```

### 2. Open the Project Folder

```bash
cd job-skill-decoder
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file using `.env.example`.

Add your API key if AI functionality is configured:

```env
OPENAI_API_KEY=your_api_key_here
PORT=5000
```

Keep your API key private. Never upload your `.env` file to GitHub.

### 5. Start the Application

```bash
npm start
```

If your project has a development script, you can also use:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 📖 How to Use

1. Open JOB SKILL DECODER in your browser.
2. Paste a job or internship description.
3. Click the Analyze button.
4. Review the job role overview.
5. Explore the top five priority skills.
6. Check the technical and soft skills breakdown.
7. Review mandatory and preferred qualifications.
8. Follow the three-level learning roadmap.
9. Track your progress using the interactive checklist.
10. Download your personalized PDF report.

## 🤖 Demo Mode

JOB SKILL DECODER supports Demo Mode, allowing users to explore the application without configuring an AI API key.

Users can try sample job descriptions and custom descriptions.

When a supported AI API key is configured, the application can provide AI-powered analysis.

## 🌐 Deployment

This project can be deployed using Render.

1. Upload your project to GitHub.
2. Log in to Render.
3. Create a new Web Service.
4. Connect your GitHub repository.
5. Configure the build and start commands.
6. Add required environment variables.
7. Deploy your application.

## 🎯 Project Objective

The main objective of JOB SKILL DECODER is to reduce confusion among students and fresh graduates when preparing for job opportunities.

It transforms complicated job descriptions into simple explanations, organized skill requirements, and actionable learning plans.

## 🔮 Future Enhancements

- Resume analysis and skill gap detection.
- Personalized course recommendations.
- Multiple job description comparisons.
- User login and registration.
- Cloud-based learning progress tracking.
- More downloadable report formats.

## 👩‍💻 Target Audience

- College students.
- Fresh graduates.
- Internship applicants.
- Job seekers.
- Early-career professionals.

## 📄 License

This project is developed for educational and learning purposes. Add an appropriate open-source license before distributing the project.

---

**JOB SKILL DECODER**

*Decode Your Dream Job. Discover the Skills. Build Your Future.*
