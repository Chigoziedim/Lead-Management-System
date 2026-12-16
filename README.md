# 🤖 AI Lead Management System

**An end-to-end automation that scores every new lead with AI, routes it to the right sales rep, follows up on its own, and reports everything live in Power BI.**

Built with **n8n · Airtable · Google Gemini · Gmail · Power BI**

---

## 📌 The Problem

Most small sales teams lose deals in the same places:

- New leads sit unread because nobody "owns" them yet
- Reps waste time on weak leads while hot ones go cold
- Follow-ups depend on someone remembering to do them
- Managers have no real-time view of the pipeline

Leads don't usually die because the product is wrong. They die because **nobody followed up**.

## 💡 The Solution

So I built a system that always does.

Once a lead comes in, the system takes it from there with no manual work:

| Step | What happens |
|------|--------------|
| 🧠 **1. AI Lead Scoring** | Google Gemini reads the lead's details and gives it a quality score and priority (e.g. Hot / Warm / Cold) with a short reason why. |
| 👤 **2. Auto-Assignment** | The lead is assigned to a sales rep automatically, so every lead has an owner within seconds. |
| 📧 **3. Instant Rep Notification** | The assigned rep gets an email straight away with the lead's details, AI score and reasoning. |
| ⏰ **4. Follow-up Tracking & Reminders** | The system tracks each lead's follow-up status and sends reminders when a lead hasn't been contacted on time. |
| 📊 **5. Live Dashboard** | A Power BI dashboard shows the whole pipeline live: leads by score, by rep, by status, and follow-up performance. |

---

## 🏗️ Architecture

```
   New Lead
      │
      ▼
┌─────────────┐      ┌──────────────────┐
│  Airtable   │ ───▶ │       n8n        │  (orchestration)
│ (lead CRM)  │      └──────────────────┘
└─────────────┘         │     │      │
      ▲                 ▼     ▼      ▼
      │           ┌────────┐ ┌─────┐ ┌──────────────┐
      │           │ Gemini │ │Gmail│ │ Reminder     │
      │           │ scoring│ │alert│ │ scheduler    │
      │           └────────┘ └─────┘ └──────────────┘
      │                 │
      └── score, rep, status written back
      │
      ▼
┌─────────────┐
│  Power BI   │  live pipeline dashboard
└─────────────┘
```

**How the pieces fit:**

- **Airtable** is the single source of truth: it stores every lead, its AI score, assigned rep and follow-up status.
- **n8n** is the engine: it watches for new leads, calls the AI, handles assignment, sends emails and runs the reminder schedule.
- **Google Gemini** does the thinking: it evaluates each lead and returns a structured score and explanation.
- **Gmail** delivers the notifications and reminders to reps.
- **Power BI** turns the Airtable data into a live dashboard for managers.

---

## ⚙️ Workflows

### 1. New Lead → Score → Assign → Notify
1. Trigger fires when a new record is added in Airtable
2. Lead data is sent to Gemini with a scoring prompt
3. Gemini returns a score, priority level and reasoning
4. n8n assigns the lead to a sales rep
5. Airtable record is updated with score, priority, rep and status
6. The rep receives an email with the full lead summary

### 2. Follow-up Tracker & Reminders
1. Scheduled trigger runs at regular intervals
2. Finds leads that are still uncontacted or overdue for follow-up
3. Sends a reminder email to the assigned rep
4. Updates the follow-up status in Airtable

### 3. Reporting
- Power BI connects to the Airtable data and refreshes to show the live state of the pipeline

---

## 📊 Dashboard Highlights

- Total leads and new leads over time
- Lead breakdown by AI priority (Hot / Warm / Cold)
- Leads per sales rep and workload balance
- Follow-up status: contacted vs. pending vs. overdue
- Conversion and response tracking

<!-- Add your dashboard screenshot here -->
<!-- ![Power BI Dashboard](images/dashboard.png) -->

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| [n8n](https://n8n.io) | Workflow automation and orchestration |
| [Airtable](https://airtable.com) | Lead database / lightweight CRM |
| [Google Gemini](https://ai.google.dev) | AI lead scoring and reasoning |
| Gmail | Rep notifications and reminders |
| Power BI | Live analytics dashboard |

---

## 🚀 Getting Started

### Prerequisites
- An n8n instance (cloud or self-hosted)
- An Airtable account and base
- A Google Gemini API key
- A Gmail account connected to n8n
- Power BI Desktop

### Setup
1. **Clone this repo**
   ```bash
   git clone https://github.com/<your-username>/ai-lead-management-system.git
   ```
2. **Set up Airtable:** create a base with a Leads table (lead details, AI score, priority, AI reasoning, assigned rep, follow-up status, dates) and a Sales Reps table.
3. **Import the workflows:** in n8n, go to *Workflows → Import from File* and import the JSON files from the `/workflows` folder.
4. **Add credentials** in n8n for Airtable, Google Gemini and Gmail.
5. **Update the IDs:** point each Airtable node to your own base and table.
6. **Activate** the workflows.
7. **Open the Power BI file** from `/dashboard` and connect it to your Airtable data.

> ⚠️ Never commit API keys or credentials. All secrets live in n8n's credential manager.

---

## 📁 Repository Structure

```
ai-lead-management-system/
├── workflows/        # n8n workflow JSON exports
├── dashboard/        # Power BI (.pbix) file
├── images/           # Screenshots of workflows and dashboard
└── README.md
```

---

## 🎯 Results & Impact

- ⚡ Every lead is scored and assigned **within seconds** of arriving
- 🎯 Reps focus on **high-quality leads first**
- 🔁 **No lead is forgotten**: follow-ups are tracked and reminded automatically
- 👀 Managers get a **real-time view** of the whole pipeline
- 🙌 Zero manual data entry between steps

---

## 🔮 Future Improvements

- WhatsApp / Telegram notifications for reps
- AI-drafted first-contact emails for each lead
- Lead capture from web forms and social media
- Smarter assignment based on rep performance and availability

---

## 👤 Author

**Chigozie Dim**, AI Automation Specialist

- LinkedIn: [linkedin.com/in/chigozie-dim-67a545271](https://www.linkedin.com/in/chigozie-dim-67a545271)
- Email: chigoziegregdim@gmail.com

⭐ If you found this project useful, consider giving it a star!
