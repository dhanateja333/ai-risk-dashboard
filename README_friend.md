# AI Transaction Risk Dashboard

An AI-powered web dashboard that scores financial transactions as **Low / Medium / High** fraud risk in real time, built for the Razorpay AI Builder Internship 2026 — AI Risk Manager Track.

## 🔗 Live Demo
Open `index.html` in any browser — no installation needed.

## Problem it solves
Payment fraud costs fintech companies billions annually. Manual fraud review is slow and unscalable as transaction volumes grow. This dashboard provides instant, automated fraud risk scoring so analysts can prioritize which transactions need human review.

## How it works
Enter 4 transaction signals:
- **Amount** — larger amounts carry higher risk
- **Hour of Day** — transactions at 12AM–4AM are flagged
- **Distance from Home** — far-from-home transactions are suspicious
- **Recent Transaction Count** — rapid successive transactions indicate fraud

The AI scoring model weights these signals and outputs:
- 🟢 **Low Risk** — transaction appears normal
- 🟡 **Medium Risk** — some signals detected, verify the user
- 🔴 **High Risk** — multiple fraud signals, recommend blocking

## Tech Stack
- HTML5, CSS3, JavaScript (vanilla)
- No external libraries or backend needed — runs entirely in the browser

## Run it
Just open `index.html` in your browser. No setup required.

## Future improvements
- Connect to a real ML backend (Python/scikit-learn)
- Add transaction history and trend analysis
- Integrate with Razorpay's payment API for live scoring
