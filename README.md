# AI Product Adoption Metrics & Health Scoring

> Framework and synthetic dataset analysis for tracking customer activation, feature usage depth, and churn risk in AI/SaaS products.

---

## Executive Overview

Measuring AI adoption requires shifting from traditional engagement metrics (like simple logins) to **outcome-based and behavioral leading indicators**. 

This repository models customer usage patterns across 500 mid-market accounts utilizing conversational voice agents and speech APIs. It defines key tracking formulas, identifies risk signals, and translates analytics into proactive customer enablement strategies.

---

## Key Performance Indicators (KPI Architecture)

| Metric | Category | Type | Calculation / Formula | Strategic Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Activation Rate** | Onboarding | Leading | $( \text{Activated Accounts} / \text{Total Signups} ) \times 100$ | Measures onboarding efficiency (< 7 days to first value) |
| **Time-To-Value (TTV)** | Onboarding | Leading | $\text{Median Days from Signup to First Agent Deployment}$ | Identifies implementation bottlenecks |
| **Feature Depth Index** | Usage | Leading | % Accounts utilizing $\ge 2$ features (e.g., TTS + Voice Cloning) | Direct predictor of long-term account retention |
| **Stalled Deployments** | Churn Risk | Leading | Accounts with Agent Created = True BUT Live Calls = 0 (14+ days) | Primary intervention signal for Customer Success |
| **Net Revenue Retention** | Expansion | Lagging | $( \text{Starting ARR} + \text{Expansion} - \text{Churn} ) / \text{Starting ARR}$ | Tracks total commercial impact of product adoption |

---

## Synthetic Dataset & Key Insights

The accompanying analysis is based on synthetic usage data modeling B2B account behaviors across several parameters: `customer_id`, `segment`, `signup_date`, `time_to_first_agent`, `weekly_active_users`, `workshop_attended`, `agent_deployed`, and `expansion_status`.

### Strategic Insights Derived from Data:

1. **Enablement Acceleration:** Accounts whose teams attended a guided onboarding workshop achieved **65% faster Time-To-Value** compared to self-serve accounts.
2. **Deployment Gap as Churn Predictor:** 82% of accounts that created an agent but failed to deploy it to production within 14 days churned within 90 days.
3. **Feature Breadth Drives Retention:** Accounts adopting both Speech Synthesis and Custom Voice Cloning demonstrated a **3.2x higher expansion rate** at renewal.

---

## Actionable Adoption Playbooks

* 🚨 **Risk Signal (Stalled Agent):** Automatically trigger an automated in-app guide and offer a 15-minute technical review call.
* 📈 **Expansion Signal (High WAU):** Notify Account Management when Weekly Active Users exceed 80% of seat capacity for cross-department upsell.

---

*Created by Mauro Bertone — AI Adoption & Customer Enablement Strategist.*
