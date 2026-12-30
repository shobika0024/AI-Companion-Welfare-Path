# AI Companion – Welfare Path

A bilingual AI-assisted platform designed to help users discover and understand government welfare schemes through simple conversations, voice interactions, and eligibility-based recommendations.

## About the Project

Welfare Path aims to make government welfare information easier to access, especially for rural and semi-urban communities.

The platform supports English and Tamil, allowing users to explore welfare schemes without needing to understand complex government documentation.

## Features

- **AI Chatbot:** Helps users find relevant government welfare schemes through natural-language queries.
- **Bilingual Support:** Supports Tamil and English.
- **Voice Search:** Allows users to interact using voice input.
- **Voice Narration:** Provides audio responses for better accessibility.
- **Scheme Recommendations:** Uses a machine learning model to identify user categories and suggest relevant schemes.
- **Nearby Service Centres:** Helps users locate nearby government e-service centres.
- **Scheme Information:** Displays scheme details, eligibility criteria, and related information.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, Vite |
| Styling | Tailwind CSS, Bootstrap-style responsive UI |
| Backend | Python, Flask |
| Machine Learning | Scikit-learn, Multinomial Naive Bayes |
| Database / Authentication | Supabase |
| APIs | REST API |
| Version Control | Git, GitHub |

## Machine Learning

The chatbot uses a text classification approach to identify user queries and categorize them into groups such as:

- Farmer
- Student
- Pregnant Women

Based on the predicted category, the application suggests relevant welfare schemes.

## Project Structure

```text
AI-Companion-Welfare-Path/
│
├── backend/
│   ├── app.py
│   ├── train_core.py
│   ├── model.pkl
│   ├── vectorizer.pkl
│   └── requirements.txt
│
├── public/
├── src/
│   ├── components/
│   ├── contexts/
│   ├── data/
│   ├── hooks/
│   ├── integrations/
│   ├── pages/
│   └── main.tsx
│
├── supabase/
├── package.json
├── vite.config.ts
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/shobika0024/AI-Companion-Welfare-Path.git
cd AI-Companion-Welfare-Path
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_PROJECT_ID=your_project_id
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
VITE_SUPABASE_URL=your_supabase_url
```

Add your own Supabase project details. Never commit private service-role keys or secrets.

### 4. Run the Frontend

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### 5. Set Up the Python Backend

Open another terminal:

```bash
cd backend
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask server:

```bash
python app.py
```

The backend runs locally on:

```text
http://127.0.0.1:5000
```

## Deployment

- **Frontend:** Vercel
- **Python Backend:** Render or another Python-compatible hosting platform.
- **Database and Authentication:** Supabase

The frontend must be configured to communicate with the deployed backend API URL.

## Future Improvements

- Improve chatbot response accuracy.
- Expand the number of supported welfare schemes.
- Enhance Tamil language processing.
- Improve eligibility-based recommendations.
- Add more accessibility features.

## Author

**Shobika Muthukumar**

B.Tech – Information Technology

GitHub: [shobika0024](https://github.com/shobika0024)

---

*AI Companion – Welfare Path: Making government welfare information more accessible through technology.*
