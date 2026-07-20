# 🛡️ CodeAlpha: Phishing & Social Engineering Defense Training (`Phish__Academy`)

An interactive, client-side web application and security awareness training suite engineered for **Task 2 (Phishing Awareness Training)** of the **CodeAlpha Cybersecurity Internship**.

Rather than relying on passive slide decks or static presentations, `Phish__Academy` functions as a dynamic training ground. It simulates real-world inbox triage, dissects URL anatomy, explains social engineering psychology, tracks user habit formation, and generates completion certificates—all running entirely within the browser without a backend server.

---

## ✨ Key Features & Course Modules

The training suite is structured into eight progressive modules (`CLEARANCE 0/2 MODULES` tracked via the top HUD bar):

### 1. `EML-01`: Email Threat Annotation Engine

* **Interactive Dissection:** Displays an annotated phishing email (`message-preview.eml`) where users can click interactive flag tags to expose hidden red flags.


* **Pattern Recognition:** Analyzes sender domain spoofing (`cloudpeak-support-team.net` vs. official `cloudpeak.com`), manufactured time urgency (2-hour lockout threats), generic salutations, and link destination mismatches (hovering reveals `cloudpeak-sso.verify-portal.io`).



### 2. `WEB-02`: URL Anatomy & Spoofed Site Analysis

* **Side-by-Side Comparison:** Contrasts a legitimate banking URL against an advanced lookalike subdomain.


* **Technical Highlights:** Explains why an HTTPS padlock icon only guarantees encrypted transit, not domain legitimacy. Breaks down **Typosquatting** (`rnicrosoft.com`, `paypa1.com`), **Subdomain Stuffing** (`nimbusbank.login.id-check.ru`), and **Punycode/Lookalike character attacks**.



### 3. `SOC-03`: Social Engineering Playbook

* **Psychological Attack Vectors:** Interactive collapsible cards detailing the core mechanics and real-world audio/text phrasing of 8 major manipulation tactics:


* *Pretexting* (fabricating vendor/auditor personas).


* *Baiting* (dangling malicious USB drives or fake $500 survey rewards).


* *Quid pro quo* (posing as IT support offering fake patch assistance).


* *Tailgating / Piggybacking* (physical security bypass via politeness).


* *Vishing & Smishing* (voice phishing over phone calls and SMS delivery alerts).


* *Authority & Urgency* (leveraging CEO impersonation and tight deadlines).


* *Spear Phishing & Whaling* (highly targeted attacks on individuals and C-suite executives).





### 4. `CASE-04`: Real-World Case Files

* **Historical Analysis:** Documents four major real-world incidents, outlining the attack vector, target, financial/data impact, and primary defensive lesson:


* *The $120M Fake-Invoice Scheme (2013–2015):* Vendor impersonation targeting major tech firms.


* *The $46.7M CEO Fraud (2015):* Executive wire-transfer spoofing.


* *The Vishing Account Hijack (2020):* Phone-based IT impersonation compromising verified social media accounts.


* *The HVAC Vendor Breach (2013):* Third-party contractor phishing leading to a 40M+ payment card breach.





### 5. `SHIELD-05`: Best Practices Interactive Checklist

* **Habit Tracking:** A 10-point actionable defense checklist (e.g., MFA enforcement, password managers, out-of-band verification, macro blocking).


* **Dynamic Visualization:** Linked directly to a real-time SVG circular progress ring (`Shield Strength`) that calculates and visually reflects defensive readiness from 0% to 100%.



### 6. `SIM-06`: Inbox Triage Simulator

* **Live Sandbox:** An interactive email client containing 8 fictional incoming messages (5 phishing attempts, 3 legitimate business communications).


* **Active Judgment:** Users must classify each email as "Phishing" or "Legitimate". For phishing emails, users must select the specific technical red flags present (e.g., suspicious domain, urgency, link mismatch, secrecy).


* **Scoring Engine:** Awards +10 base points for correct classification and +5 bonus points per correctly identified red flag, up to a maximum score of **130 points**. Provides instant detailed feedback explaining the exact indicators missed or identified.



### 7. `QZ-07`: Interactive Knowledge Check

* **Scored Evaluation:** A 15-question multiple-choice evaluation covering attack recognition, social engineering definitions, and defensive protocols.


* **Instant Feedback Loop:** Features dynamic visual progress tracking, immediate correct/incorrect highlighting, and detailed technical explanations for every answer.



### 8. `BOARD-08`: Leaderboard & Certificate Generator

* **Global Leaderboard:** Ranks top defenders based on a composite score (`Score = (Quiz Score * 10) + Simulator Score`, max 280 points).


* **Automated Completion Recognition:** Unlocks a completion badge and generates a downloadable verification certificate (`phish-academy-certificate-<name>`) automatically the moment both the simulator and quiz are completed.



---

## 🏗️ System Architecture & Storage Layer

```
┌────────────────────────────────────────────────────────────┐
│                        BROWSER UI                          │
│                                                            │
│  [SIM-06 Inbox Triage] ──┐                                 │
│  [QZ-07 Quiz Engine]   ──┼──▶ [ PROGRESS OBJECT (Memory) ] │
│  [SHIELD-05 Checklist] ──┘                 │               │
│                                            ▼               │
│  [BOARD-08 Leaderboard] ◀─── [ window.storage (API) ] ─────┤
└────────────────────────────────────────────────────────────┘

```

`Phish__Academy` operates completely serverless. There is no Node.js, Python Flask, or backend database process required. It leverages the built-in `window.storage` persistent key-value API provided by the runtime to maintain state across user sessions.

### Data Storage Schemas

#### 1. Personal Progress (`key: "progress"`, `shared: false`)

Scoped individually to the user session and stored as a serialized JSON string:

```json
{
  "checklist": ["hover", "domain", "mfa", "pwmanager"],
  "quizBest": 14,
  "quizAttempts": 1,
  "simBest": 125,
  "simDone": true,
  "quizDone": true
}

```

* **`checklist`** (`string[]`): Array of completed best-practice IDs driving the shield meter.


* **`quizBest`** (`number`): Highest score achieved on the 15-question quiz.


* **`simBest`** (`number`): Highest score achieved on the inbox triage simulator.


* **`simDone` / `quizDone**` (`boolean`): Flags unlocking the certificate generator and leaderboard submission.



#### 2. Global Leaderboard (`key: "leaderboard"`, `shared: true`)

A shared JSON array visible to all users accessing the module, automatically sorted descending by score and trimmed to the top 10 entries:

```json
[
  { "name": "dinesh_r", "score": 270, "date": "2026-07-20" },
  { "name": "shadow_actual", "score": 255, "date": "2026-07-19" }
]

```

---

## 🚀 How to Run the Application

Because `Phish__Academy` is engineered as a self-contained web suite, executing it is straightforward depending on your environment.

### Method 1: Inside the AI Workbench / Artifact Runtime (Intended Environment)

This application is natively built to run inside web-based artifact runtimes that inject the `window.storage` persistence API.

1. Open the artifact preview interface containing `phishing-academy.html`.


2. The application will immediately initialize, call `loadProgress()` and `loadLeaderboard()`, and render your saved clearance state.



### Method 2: Running Locally in a Standard Web Browser

If you want to run the project locally on your machine outside of an AI runtime, simply open the HTML file:

1. Clone or download the repository:
```bash
git clone https://github.com/rdineshd176-png/CodeAlpha_-Phishing_Awareness_Training-Phish_Academy-.git
cd CodeAlpha_-Phishing_Awareness_Training-Phish_Academy-.git

```


2. Open `phishing-academy.html` directly in any modern web browser (Chrome, Firefox, Edge, Brave):


* **Windows:** Double-click `phishing-academy.html` or run `start phishing-academy.html` in your terminal.
* **Linux:** Run `xdg-open phishing-academy.html`.
* **macOS:** Run `open phishing-academy.html`.



> **⚠️ Local Storage Fallback Note:** When opened directly in a standard web browser via `file://`, the native `window.storage` API will not exist. To enable permanent local persistence outside of the artifact runtime, add a simple `localStorage` wrapper at the top of the `<script>` tag in `phishing-academy.html`:
> 
> 
> ```javascript
> if (!window.storage) {
>   window.storage = {
>     get: async (k) => ({ value: localStorage.getItem(k) }),
>     set: async (k, v) => { localStorage.setItem(k, v); return { value: v }; },
>     delete: async (k) => { localStorage.removeItem(k); return { deleted: true }; }
>   };
> }
> 
> ```
> 
> 

---

## 📊 Evaluation & Scoring Mechanics

To earn the verification certificate and unlock leaderboard submission, participants must clear both active evaluation modules:

| Module | Max Raw Score | Weight / Multiplier | Max Leaderboard Points | Passing Criteria |
| --- | --- | --- | --- | --- |
| **`SIM-06`: Inbox Simulator** | 130 pts | 1x | 130 pts | All 8 emails classified

 |
| **`QZ-07`: Knowledge Check** | 15 pts | 10x | 150 pts | 100% completion (15/15 answered)

 |
| **Total Composite Score** | — | — | **280 pts** | `CLEARANCE 2/2` unlocked

 |

### Certificate Generation Protocol

The moment `simDone` and `quizDone` evaluate to `true`:

1. The system checks the input field `lbNameInput`.


2. If a handle is present, the suite dynamically constructs a completion verification file containing the user's name, completion date, quiz score, simulator score, and shield strength percentage.


3. The browser automatically initiates a download for `phish-academy-certificate-<name>` without routing data through an external server.



---

## 🔌 Extending to a Production REST Backend

If deploying this suite to a production web server where central authentication, server-side anti-cheat validation, or enterprise-wide analytics are required, the storage layer can be cleanly detached.

The application architecture isolates all data operations into four wrapper functions. To connect a real backend, simply replace the internal `window.storage` calls with standard `fetch()` requests pointing to your REST API:

| Internal Function | Recommended REST Endpoint | HTTP Method | Payload / Response |
| --- | --- | --- | --- |
| `loadProgress()` | `/api/v1/user/progress` | `GET` | Returns user JSON object

 |
| `saveProgress(p)` | `/api/v1/user/progress` | `PUT` | Sends updated progress JSON

 |
| `loadLeaderboard()` | `/api/v1/leaderboard?limit=10` | `GET` | Returns top 10 array

 |
| `pushLeaderboard(entry)` | `/api/v1/leaderboard` | `POST` | Submits score, returns updated array

 |

---

## 🗂️ Repository Manifest

```text
CodeAlpha_Phishing_Awareness_Training/
│
├── phishing-academy.html    # Core application: styles (CSS tokens), layout, and JS logic[cite: 6]
└── README.md                # Technical documentation and system architecture guide[cite: 6]

```

*Developed as a Task 2 Project for the **CodeAlpha Cybersecurity Internship**.*