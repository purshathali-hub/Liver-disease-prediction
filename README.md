# 🩺 AI-Based Liver Disease Risk Assessment

An AI-powered web application that accepts patient-related information and laboratory values to generate an educational liver disease risk estimate. Built using React, TypeScript, Vite, and the Google Gemini API.

The project aims to present health-related information through a simple, interactive interface with understandable explanations and general recommendations.

> **Disclaimer:** This application is for educational and informational purposes only. It is not a medical diagnostic tool. Its AI-generated results are not clinically validated and must not replace professional medical advice, laboratory interpretation, or diagnosis by a qualified healthcare professional.

## ✨ Key Features

- **Patient Information Form:** Enter age, gender, and selected laboratory values.
- **AI-Powered Risk Estimation:** Uses the Google Gemini API to generate an educational risk category.
- **Risk Categories:** Displays a result such as No Disease, Low Risk, Moderate Risk, or High Risk.
- **Result Explanation:** Provides a simple explanation of the generated estimate.
- **Risk Factors:** Highlights input values identified as relevant to the estimate.
- **General Recommendations:** Displays non-prescriptive suggestions and encourages professional consultation.
- **Loading and Error Handling:** Provides feedback while processing requests and when the AI service is unavailable.
- **Responsive Interface:** Designed for a straightforward user experience.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | TypeScript, JavaScript |
| Frontend Framework | React |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| AI Integration | Google Gemini API |
| API Package | `@google/genai` |
| Development Tools | Node.js, npm |
| Machine Learning Exploration | Python, Jupyter Notebook |

## 🏗️ Application Architecture

The application follows a component-based frontend architecture.

1. **User Interface:** React components provide the patient information form and display the generated results.
2. **Application Logic:** `App.tsx` manages form data, loading states, errors, and prediction results.
3. **AI Service:** `geminiService.ts` sends the submitted information to the Google Gemini API and processes its structured response.
4. **Result Display:** The application presents the generated risk category, explanation, risk factors, and recommendations.

## 🏗️ Application Architecture

![Liver Disease Prediction Application Architecture](liver-disease-architecture.webp)

*Architecture diagram showing the React components, application state, Gemini service, and shared data contracts.*

*Architecture diagram generated using GitDiagrams.*
## 🔄 Application Workflow

1. The user opens the application.
2. Patient information and laboratory values are entered.
3. The application validates and submits the form.
4. The Gemini service processes the submitted information.
5. The application receives a structured response.
6. The result and accompanying explanation are displayed.

## 📂 Project Structure

```text
Liver-disease-prediction/
│
├── components/
│   ├── Header.tsx
│   ├── PredictionForm.tsx
│   ├── ResultDisplay.tsx
│   ├── Loader.tsx
│   └── Footer.tsx
│
├── services/
│   └── geminiService.ts
│
├── App.tsx
├── constants.ts
├── types.ts
├── index.tsx
├── index.html
├── vite.config.js
├── package.json
├── liver_disease_prediction.ipynb
├── Untitled26.ipynb
└── README.md
```

*The structure above describes the main application files; additional configuration and generated files may also be present.*

## 🚀 Installation and Setup

### Prerequisites

- Node.js
- npm
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/purshathali-hub/Liver-disease-prediction.git
```

### 2. Open the project directory

```bash
cd Liver-disease-prediction
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure the API key

Create a `.env.local` file in the project root directory and add:

```env
VITE_API_KEY=your_gemini_api_key
```

Replace the placeholder with your own API key. Never upload your actual API key to GitHub.

**Security note:** Vite exposes variables prefixed with `VITE_` to browser-side code. For a production application, move Gemini API requests to a secure backend rather than exposing the API key in the frontend.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### 6. Create a production build

```bash
npm run build
```

## 📓 Machine Learning Exploration

The repository also contains Jupyter Notebook files for machine-learning-related exploration.

These notebooks are separate from the current React application's prediction workflow. The live application's prediction request is handled through the Google Gemini API.

## ⚠️ Current Limitations

- AI-generated estimates are not clinically validated.
- The application does not provide a confirmed medical diagnosis.
- Prediction quality and consistency depend on the AI service and the information supplied.
- A reliable, independently validated clinical prediction model is not integrated into the current web application.
- The frontend currently requires a Gemini API key.

## 🔮 Future Enhancements

- Integrate a properly trained and independently evaluated machine-learning model.
- Add secure backend API integration.
- Improve input validation and error handling.
- Add user authentication and secure prediction history.
- Provide visual explanations of relevant laboratory values.
- Conduct appropriate clinical validation before considering real-world healthcare use.

## 👨‍💻 Project Purpose

This project demonstrates the development of an AI-integrated healthcare-oriented web application using modern frontend technologies and generative AI.

It is an educational software project, not a substitute for professional medical evaluation.
