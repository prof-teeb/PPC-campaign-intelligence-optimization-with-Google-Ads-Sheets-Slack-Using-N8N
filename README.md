# 🚀 PPC Campaign Intelligence & Optimization (n8n Workflow)

An automated, data-driven PPC intelligence engine orchestrated via **n8n**. This workflow connects directly with the **Google Ads API** to fetch daily campaign metrics, analyzes performance through an intelligent mathematical scoring system, logs analytics data to **Google Sheets**, and dispatches hyper-targeted, real-time strategy updates via **Slack** and **Email**.

---

## 🛠️ System Architecture & Workflow Pipeline

The workflow functions through five core computational stages executed automatically on a daily schedule:

### 1. Ingestion & Scheduled Extraction
* **Cron Trigger:** Fires automatically every 24 hours (configured by default for daily monitoring).
* **Google Ads Fetcher:** Queries active PPC campaign instances to retrieve foundational metrics: Clicks, Impressions, Conversions, and Ad Spend (`cost_micros`).

### 2. Algorithmic Intelligence Scoring (`AI Performance Analysis`)
A native JavaScript node acts as the evaluation matrix. It calculates key performance indicators (KPIs) and assigns performance points out of a maximum score of 100:
* **CTR Evaluation (30 pts):** Evaluates ad copy relevance and interest based on click-through rates.
* **Conversion Rate Matrix (35 pts):** Gauges traffic intent and landing page user experience.
* **Cost Efficiency Index (25 pts):** Analyzes target acquisition thresholds based on Cost per Conversion.
* **Traffic Volume Baseline (10 pts):** Factors statistical significance based on click volumes.

### 3. Smart Routing & Segmentation
* **Route by Performance:** Conditional processing separates data into two pipelines based on calculated performance tiers (`Excellent`, `Good`, `Fair`, `Underperforming`) to target specific actions.

### 4. Direct Team Communication Loops
* **Scale Automation Channel:** Instantly triggers an alert on Slack for high-performing campaigns, suggesting budget increases of 20–30%.
* **Performance Alert Channel:** Sends critical warning or urgent alerts on Slack for underperforming channels requiring review within 24 hours.
* **Strategy Dispatcher:** Generates comprehensive HTML emails detailing distinct next-steps for marketing engineers based on performance level.

### 5. Centralized Metrics Logging
* **Dashboard Engine:** Compiles dynamic analytics entries into Google Sheets for historical record management and updates.
* **Summary Transformer:** Aggregates macro KPIs (Total Spend, Cross-Campaign Averages) to provide high-level daily management updates.

---

## 📊 Performance Tier Threshold Matrix

| Tier Name | Score Range | Operational Insights / Action Plan |
| :--- | :--- | :--- |
| **Excellent** 🚀 | $\ge 75$ | High conversion efficiency. Scalable template candidate. Increase spend immediately by 20-30%. |
| **Good** ✅ | $55 - 74$ | Strong structural indicators. Optimize individual ad-groups and incrementally scale up. |
| **Fair** ⚠️ | $35 - 54$ | Baseline performance. Requires split-testing ad creative and micro landing page enhancements. |
| **Underperforming** 🔴 | $< 35$ | Budget drain. High risk of poor audience matching. Immediate 24hr technical audit needed. |

---
<img width="1069" height="616" alt="PPC campaign intelligence   optimization with Google Ads, Sheets   Slack" src="https://github.com/user-attachments/assets/642a84a4-4ea1-41c2-85af-c2052d62fb73" />

---

## 📋 Google Sheets Layout Requirements

Ensure your designated target Google Spreadsheet contains two configured sheets:

### 1. `Daily Performance` (Main Dashboard)
* **Required Column Headers:** `Campaign`, `Status`, `Date`, `Score`, `Tier`, `Clicks`, `Impressions`, `CTR`, `CPC`, `Conv Rate`, `Conversions`, `Cost`, `Cost/Conv`.

### 2. `Campaign Log` (Historical Archive)
* **Required Column Headers:** `Timestamp`, `Campaign`, `Score`, `Tier`, `Alert Level`, `Cost`, `Conversions`, `Cost/Conv`.

---

## 🚀 Setup & Execution Guide

1. **Import Blueprint:** Download the workflow JSON file. Within your n8n workspace dashboard, open an empty workspace, select **Import from File** from the settings menu, and upload the source.
2. **Configure Node Credentials:**
   * **Google Ads Node:** Set up OAuth2 web credentials linked with a verified Google Ads developer token.
   * **Google Sheets Node:** Authorize target sheets drive read/write access permissions.
   * **Slack Node:** Insert the targeted incoming webhook URL or app integration bot token.
   * **Send Email Node:** Configure target SMTP settings or authorized relay endpoints.
3. **Map Spreadsheet Identity:** Replace placeholder `your-dashboard-spreadsheet-id` string parameters in the Sheet append nodes with your spreadsheet's unique ID token.
4. **Deploy Lifecycle Automation:** Toggle the setup switch on the workspace canvas from inactive to **Active**.

---

## 📄 License
This automation architecture blueprint is distributed under the [MIT License](LICENSE).
