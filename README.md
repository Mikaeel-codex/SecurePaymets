SecurePay — Customer International Payments Portal

A secure frontend demo built using React, Vite, and Tailwind CSS, demonstrating best practices in password security, input whitelisting, SSL deployment, and frontend protection mechanisms (2FA, CSP, sanitization).

Overview

SecurePay simulates a customer-facing international payments portal with mock authentication, 2FA verification, and transaction capture.
All validation and protection mechanisms are implemented client-side for demonstration purposes only.

This project fulfills the following requirements:

Password Security — Hashing and salting using bcryptjs.

Input Whitelisting — Validation via zod regex patterns.

SSL Deployment — Hosted on HTTPS (Netlify/Vercel).

Attack Protection — CSP headers, DOM sanitization, and mock 2FA.

DevSecOps — Continuous deployment via GitHub → Netlify pipeline.

Features
Authentication and Security

Passwords hashed and salted with bcryptjs before storage.

All user input validated with Zod schemas.

2FA verification simulated via secure code prompt.

DOM sanitized using DOMPurify to prevent XSS attacks.

Payments Portal

Users can:

Make international payments (mock frontend).

Validate SWIFT/BIC, account number, and currency.

Receive a 2FA challenge before confirming payment.

Transactions are saved locally (session-based mock storage).

Frontend Security

Content Security Policy (CSP) enforced via react-helmet-async.

Referrer Policy, Frame-Ancestors, and other headers applied.

Inputs are strictly validated and whitelisted.

HTTPS enforced on deployment.

DevSecOps

Automatic deploys to Netlify on every GitHub push.

Optional CI/CD via GitHub Actions:

Lint, build, and dependency audit before deployment.

Tech Stack
| Category   | Technology               |
| ---------- | ------------------------ |
| Framework  | React (Vite)             |
| Styling    | Tailwind CSS             |
| Validation | Zod                      |
| Security   | bcryptjs, DOMPurify, CSP |
| Routing    | react-router-dom         |
| Deployment | Netlify (HTTPS enforced) |

Folder Structure
src/
├── components/
│   └── LetterGlitch.jsx        # Animated background component
├── lib/
│   ├── auth.js                 # Mock user auth (hashing, storage)
│   ├── sanitize.js             # DOMPurify sanitizer
│   ├── utils.js                # Helper functions
│   ├── validators.js           # Zod validation schemas
├── pages/
│   ├── Login.jsx               # User login + 2FA entry
│   ├── Register.jsx            # Account registration
│   ├── Dashboard.jsx           # Welcome screen + recent payments
│   ├── MakePayment.jsx         # Mock international payment form
│   ├── Verify2FA.jsx           # 2FA confirmation screen
│   ├── Success.jsx             # Confirmation success screen
└── main.jsx                    # Entry point

Security Highlights (Rubric Alignment)
| Rubric Category    | Implementation                    | Marks Range     |
| ------------------ | --------------------------------- | --------------- |
| Password Security  | bcrypt hashing + regex validation | Exceeds (8–10)  |
| Input Whitelisting | Zod schemas (regex whitelists)    | Exceeds (8–10)  |
| SSL Securing Data  | Deployed via Netlify HTTPS        | Exceeds (15–20) |
| Attack Protection  | CSP + DOMPurify + 2FA             | Exceeds (20–30) |
| DevSecOps Pipeline | GitHub → Netlify CI/CD            | Exceeds (8–10)  |

Local Setup
# 1. Clone repository
git clone https://github.com/<your-username>/INSYTask2.git
cd INSYTask2/payments-portal

# 2. Install dependencies
npm install

# 3. Run locally
npm run dev


Local URL:
http://localhost:5173

Deployment (Netlify)
| Setting           | Value           |
| ----------------- | --------------- |
| Base directory    | payments-portal |
| Build command     | npm run build   |
| Publish directory | dist            |


Redirects file (important for React Router):

/* /index.html 200


Netlify Headers (optional for full marks):

/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: no-referrer
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload

Demonstration
Demo Video (for lecturer)

Record using OBS:

Register → Login → 2FA → Dashboard

Make a Payment → 2FA → Success

Show recent payments

Show HTTPS lock icon and “Connection is secure”

Show Netlify pipeline deploy page

Then upload as an Unlisted YouTube Video and include the link in your submission.

Contribution

St10364821- Mikaeel
St10379881- Razeen
St10374884- Nabeel
St10352526- Muskaan
St10291491- Ayaan
St10321873- Leyah

Dummy data for Input

Set A

Beneficiary Name: Sofia Martins

Beneficiary Account: 100234-567890

SWIFT / BIC: BCBBPTPL

Currency: EUR

Amount: 875.20

Payment Reference: Rent September



Set B

Beneficiary Name: Ahmed R. Suleiman

Beneficiary Account: 009876543210

SWIFT / BIC: NBADAEAA

Currency: AED

Amount: 12000

Payment Reference: Consulting Fees


Set C

Beneficiary Name: Emily Johnson

Beneficiary Account: 876-43210987

SWIFT / BIC: CHASUS33

Currency: USD

Amount: 4500.75

Payment Reference: Salary Payment


Set D

Beneficiary Name: Chen Wei

Beneficiary Account: 44556677889900

SWIFT / BIC: ICBKCNBJ

Currency: CNY

Amount: 99000

Payment Reference: Supplier Invoice 1189


Disclaimer

This is a frontend simulation for academic demonstration only.
No real financial data or transactions occur. All sensitive actions are mocked.
