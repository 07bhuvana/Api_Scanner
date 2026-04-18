# Api_Scanner
AI-powered secret scanner for public GitHub repos that detects exposed credentials using regex and entropy analysis. Uses a Random Forest model to reduce false positives by predicting exploitation risk, maps issues to ISO 27001, GDPR, PCI-DSS, and provides actionable remediation via an interactive dashboard..


Here's a clean README for your project:

---

# 🔐 SecretSentry — AI-Powered Secret Detection & Compliance Scanner

A smart, ML-driven security tool that scans public GitHub repositories for leaked credentials and maps findings to global compliance frameworks.

---

## 🚨 The Problem

Hardcoded secrets (API keys, database credentials, tokens) committed to GitHub are exploited by bots **within seconds** of a `git push`. Existing scanners are "dumb" — they flood developers with false positives, cause alert fatigue, and can't distinguish a live production key from a harmless test value.

---

## ✨ What It Does

SecretSentry goes beyond pattern matching with a **4-phase intelligent pipeline**:

| Phase | What Happens |
|---|---|
| **1. Acquisition** | Validates GitHub URL, shallow-clones the repo, parses `.env`, `.json`, `.yml`, `.py`, `.js` files |
| **2. Detection** | Runs Regex signatures (AWS `AKIA`, Stripe `sk_live`) + Shannon Entropy for custom/unstructured secrets |
| **3. AI Risk Scoring** | A Random Forest model predicts `Exploitation Probability`; computes `Risk Score = (P_exp × Impact) + Compliance_penalty` |
| **4. Compliance Report** | Maps each finding to ISO 27001, GDPR Article 32, and PCI-DSS Requirement 3 |

---

## 🛠️ Tech Stack

- **Frontend:** React.js — interactive risk heatmap dashboard
- **Backend:** Python 3.10 + FastAPI (async scanning)
- **ML Engine:** Scikit-Learn — Random Forest classifier
- **Detection:** Custom Regex library + Shannon Entropy heuristics

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/your-org/secretsentry.git
cd secretsentry

# Install backend dependencies
pip install -r requirements.txt

# Install frontend dependencies
cd frontend && npm install

# Run the app
uvicorn main:app --reload
```

---

## 📊 Key Features

- **False Positive Reduction** — Context-aware analysis (file type, variable names, `prod` vs `test` keywords)
- **Liveness Detection** — Predicts whether a secret is active or a dead mock credential
- **Remediation Guidance** — Per-finding instructions: revoke, `git filter-repo` cleanse, pre-commit hook setup
- **Compliance Mapping** — Automatic alignment to ISO 27001, GDPR, and PCI-DSS

---

## ⚠️ Ethical Use

This tool is designed for **public repositories only**. Scanning private repositories without authorization is prohibited.

---

## 📄 License

MIT License — see `LICENSE` for details.
