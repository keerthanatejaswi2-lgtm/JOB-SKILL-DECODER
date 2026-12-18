# JOB SKILL DECODER

**Decode Your Dream Job. Discover the Skills. Build Your Future.**

JOB SKILL DECODER is an AI-powered career clarity and study-roadmap web application for college students and early-career applicants. Paste a job or internship description to receive a plain-English role breakdown, prioritized skills, qualification categories, a three-level learning roadmap, an interactive progress checklist, and a downloadable PDF report.

## Features

- **Job description analyzer:** Paste a job or internship description, validate its length, load a sample, clear the editor, and view loading feedback.
- **Plain-English role overview:** Identify the job title, company (when stated), experience level, job type, summary, and responsibilities. Missing details should be shown as not specified rather than guessed.
- **Top five skills to learn first:** Prioritize skills in a beginner-friendly order and provide estimated learning times.
- **Technical skills breakdown:** Group programming languages, frameworks and libraries, and tools and technologies into Essential, Important, and Optional tiers, with beginner suggestions.
- **Evidence-based soft skills:** Extract soft skills only when the job posting provides supporting evidence, and explain why each matters.
- **Qualifications and eligibility:** Separate mandatory and preferred qualifications, and identify education and certifications.
- **Three-level learning roadmap:** Provide Beginner, Intermediate, and Advanced levels with objectives, practice activities, and mini-project ideas.
- **Interactive progress checklist:** Track milestones, display a live progress bar, and persist completion state in browser `localStorage`.
- **PDF report export:** Download a multi-section report containing the role overview, skills, qualifications, roadmap, and checklist progress.
- **Demo mode:** Run sample and custom-description analysis without an API key. When an AI API is configured, the backend can use it for enhanced analysis.

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** Node.js and Express.js
- **Deployment configuration:** Render (`render.yaml`)

## Project Structure

```text
job-skill-decoder/
├── public/
│   ├── app.js          # Frontend application logic
│   ├── index.html      # Main HTML entry point
│   └── styles.css      # Application styling
├── .env.example        # Environment variable template
├── .gitignore          # Git ignored files
├── package.json        # Project metadata and scripts
├── render.yaml         # Render deployment configuration
├── server.js           # Node.js / Express backend server
└── README.md
```

## Requirements

- Node.js (use a current LTS release)
- npm (installed with Node.js)
- A modern web browser

An AI API key is optional if the project is configured to support automatic demo mode.

## Setup and Run Locally

### 1. Get the project

If the project is hosted in your Git repository, clone it and enter the folder:

```bash
git clone https://github.com/<your-username>/job-skill-decoder.git
cd job-skill-decoder
```

If you already have the project folder on your computer, open that folder in VS Code instead.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables (optional)

Copy `.env.example` to `.env` and add your AI provider key if you have one and the backend supports it.

Example:

```env
OPENAI_API_KEY=your_api_key_here
PORT=5000
```

Keep real API keys private. Do not commit `.env` to GitHub or paste a secret key into frontend code. If no key is configured, the app should use Demo Mode.

### 4. Start the application

Check the scripts in `package.json`. For a typical Express project, run:

```bash
npm start
```

If the project defines a development script, you may instead use:

```bash
npm run dev
```

The local addresses used by the project configuration may be:

- Frontend: `http://localhost:5173` (if a Vite frontend is configured)
- Backend: `http://localhost:5000`

For the supplied Vanilla JavaScript structure, Express may serve the frontend directly. In that case, open the local URL printed in the terminal after starting the server. Use the actual scripts and port defined in your `package.json` and `server.js`.

## How to Use

1. Open JOB SKILL DECODER in your browser.
2. Paste a complete job or internship description into the analyzer.
3. Or choose the built-in sample description to try the app.
4. Submit the description and wait for the analysis to finish.
5. Review the role overview and responsibilities.
6. Study the top-five priority skills and technical skill categories.
7. Check mandatory and preferred qualifications, education, and certifications.
8. Follow the Beginner, Intermediate, and Advanced roadmap.
9. Mark completed milestones in the checklist. Your progress is saved in the browser.
10. Download the PDF report to keep or share your learning plan.

## Demo Mode and AI Mode

**Demo Mode** allows the application to work without an API key. It should return a predictable demonstration analysis for the sample and custom descriptions, depending on the implementation. Demo output is illustrative and should not be treated as a verified assessment of an employer's requirements.

**AI Mode** can be enabled by configuring a supported provider key on the backend. Keep API calls on the server; never expose secret keys in browser JavaScript. Check `server.js` and `.env.example` for the exact provider and environment variable names supported by your implementation.

## Deployment on Render

The repository includes `render.yaml` as a deployment configuration starting point.

1. Push the project to a GitHub repository.
2. Sign in to Render and create a new service from that repository.
3. Review the build and start commands in `render.yaml` and `package.json`.
4. Add required environment variables in the Render service settings. Add an AI key only if you intend to use AI mode.
5. Deploy the service and open the generated Render URL.
6. Test both sample and custom job descriptions, checklist persistence, and PDF export.

Do not commit secrets to the repository. Confirm that the service's start command and port handling match the actual backend code before deploying.

## Troubleshooting

- **`npm` or `node` is not recognized:** Install Node.js LTS, restart the terminal, and check `node -v` and `npm -v`.
- **Dependency or module errors:** Run `npm install` from the project root and review the first error shown in the terminal.
- **Port already in use:** Stop the other process using the port or configure a different port supported by the server.
- **Frontend cannot reach the backend:** Confirm the backend is running and check the API base URL and CORS settings.
- **AI analysis does not work:** Verify the environment variable name, key validity, provider configuration, and server logs. Restart the server after changing `.env`.
- **Checklist progress is not retained:** Use the same browser and site origin. Clearing browser storage or using a different browser/profile can remove or separate saved progress.
- **PDF export fails:** Check the browser console for errors and confirm the PDF export library or server-side PDF dependency is installed, depending on the implementation.

## Privacy and Responsible Use

- Job descriptions may contain personal or confidential information. Remove sensitive details before submitting them.
- Do not expose API keys in frontend code or public repositories.
- Treat generated skill priorities and learning-time estimates as guidance, not guarantees.
- Always compare the analysis with the original job posting and the employer's official requirements.

## Future Enhancements

- User accounts and cloud-synced progress
- Multiple job-description comparisons
- Links to curated courses and learning resources
- Resume-to-job skill gap analysis
- More export formats and customizable reports

## License

Add a license file before distributing the project. Until a license is selected and included, all rights remain with the project owner.

---

**JOB SKILL DECODER — Decode your dream job. Discover the skills. Build your future.**
