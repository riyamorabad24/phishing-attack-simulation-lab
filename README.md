# phishing-attack-simulation-lab
Ethical phishing simulation project using Kali Linux and Zphisher to demonstrate social engineering attacks in a controlled lab environment
# Phishing Attack Simulation (Ethical Lab)

## 📌 Objective

To understand phishing attacks and social engineering techniques by simulating a credential harvesting scenario in a controlled lab environment.

---

## 🛠️ Tools & Environment

* Kali Linux (VMware)
* Zphisher (Open-source phishing framework)
* Browser (for testing phishing page)

---

## ⚙️ Methodology

1. Cloned the open-source phishing tool:
   git clone https://github.com/htr-tech/zphisher.git

2. Navigated to directory and executed the tool:
   cd zphisher
   sudo bash zphisher.sh

3. Selected a phishing template (Netflix login page)

4. Hosted phishing page locally:
   http://127.0.0.1:8080

5. Simulated user login using test credentials

6. Captured login data via terminal output

---

## 📸 Screenshots

### 1. Tool Setup

* Zphisher interface showing attack options

### 2. Phishing Page

* Fake Netflix login page hosted locally

### 3. Credential Capture

* Terminal showing captured email and password (test data only)

---

## 📊 Observations

* Phishing pages can closely replicate real websites
* Users may not notice difference in fake vs real page
* Credentials are captured in plain text

---

## 🔐 Prevention Techniques

* Always verify website URLs
* Use Multi-Factor Authentication (MFA)
* Avoid clicking unknown links
* User awareness training

---

## ⚠️ Disclaimer

This project was performed strictly in a controlled lab environment for educational purposes only.
No real users or sensitive data were involved.
