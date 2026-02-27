# SDC Fintech Internship – Case Study

During my 6‑month internship at **SDC**, a fintech company focused on trading and investment products, I worked as a **Junior Full‑Stack Developer** on three main areas:

- Automated trading strategies  
- Real‑time analytics dashboards  
- Internal email automation for marketing and operations  

This case study summarizes the main problems I worked on, how I approached them, and the impact on the business.

---

## Problem & Goals

SDC needed to:

1. Automate trading strategies instead of running them manually.  
2. Give the team a **real‑time view of user activity** (sign‑ups, logins, verified users, etc.).  
3. Replace **manual email campaigns** (copy/paste, Gmail limits) with one internal dashboard for segmented campaigns.

My role was to help design and implement solutions for these three areas as part of a small engineering team.

---

## 1. Automated Trading Strategies (Python)

**Goal:** Run trading strategies automatically with simple risk management instead of manual execution.

### What I did
- Implemented strategy logic in **Python** based on price data and technical conditions.  
- Added basic risk management (position sizing, stop loss / take profit).  
- Logged trades for later analysis and backtesting.  
- Separated configuration (symbols, timeframes, risk) from core logic for easier tuning.

## Example of the logic (simplified)
python

Pseudo-code for a strategy loop
while market_is_open:
    prices = get_recent_prices(symbol, timeframe="M1", limit=100)
    signal = get_strategy_signal(prices)   # e.g. moving average crossover

    if signal == "BUY":
        open_position(symbol=symbol, direction="BUY", risk=0.5)
    elif signal == "SELL":
        open_position(symbol=symbol, direction="SELL", risk=0.5)

    sleep(60)  # wait for next bar
Result
Provided a runnable base for automated strategies instead of manual clicking.

Made it easier for the team to experiment with and iterate on different setups.

2. Real‑Time User Dashboard (React + Chart.js)
Goal: Give the team a live overview of platform activity.

What I did
Designed and built a React dashboard that displays 5 key KPIs:

Total Users

Active Today

Logged This Week

New This Week

Verified Users

Used Chart.js and summary cards to visualise the data.

Implemented an auto‑refresh every 30 seconds that pulls metrics from the backend (PHP + database).

Added loading and error states and made the layout responsive.

Refresh pattern (simplified)
js
useEffect(() => {
  const fetchMetrics = () => {
    fetch('/api/metrics')
      .then(res => res.json())
      .then(data => setMetrics(data))
      .catch(() => setError(true));
  };

  fetchMetrics();                      // initial load
  const id = setInterval(fetchMetrics, 30000);  // refresh every 30s
  return () => clearInterval(id);
}, []);
Result
Reduced manual checking and ad‑hoc SQL queries by about 70%.

Helped non‑technical stakeholders understand platform health at a glance.

3. Email Automation Dashboard (PHP + Brevo)
Goal: Build an internal dashboard to send targeted email campaigns to different user segments from one place.

What I did
Built a single-page dashboard (HTML/CSS, JavaScript, PHP backend) to:

Load users from different data sources (registrations, investment users, payment records).

Filter recipients by:

Group (e.g. webinar / investment / payment / all users)

Amount ranges (for example low / medium / high spenders)

Product purchased

Upload additional email lists from CSV/TXT (“manual uploads”).

Choose a saved template or write a custom subject and message.

Attach optional media (image or video) and a call‑to‑action button (text + HTTPS link).

Send campaigns via Brevo SMTP API.

Sending flow (simplified)
php
// 1) Collect selected recipients (deduplicated)
$recipients = getSelectedRecipientsFromRequest();

// 2) Build HTML email
$htmlContent = buildEmailHtml($templateBody, $namePlaceholder, $mediaUrl, $buttonLink, $buttonText);

// 3) Call email provider API
$response = sendEmailProvider([
    'sender'   => ['name' => $senderName, 'email' => $senderEmail],
    'to'       => $recipients,
    'subject'  => $subject,
    'htmlBody' => $htmlContent,
]);
Result
Enabled campaigns targeting hundreds of user segments with a few clicks.

Improved campaign speed and consistency significantly compared to manual sending.

Gave marketing and operations a modern, unified tool instead of spreadsheets and copy‑paste.

UI/UX & Frontend Work
Besides backend logic, I also worked heavily on the UI/UX:

Redesigned more than 60 pages (landing pages, registration, dashboards).

Improved typography, spacing, and colour system for better readability and trust.

Simplified forms and calls‑to‑action to increase conversions.

Collaborated with the team using Git branches, pull requests, and code reviews.

Tech Stack
Languages: Python, PHP, JavaScript

Frontend: React, Chart.js, HTML5, CSS3, vanilla JS

Backend: PHP, REST‑style endpoints, MySQL or similar relational database

Email: Brevo SMTP API

Design: Figma

Tools: Git, GitHub, Linux hosting

Note
This repository is a case study only.
The actual production code, API keys, database schema, and private company data are not published here for confidentiality reasons. The code snippets above are simplified examples to illustrate the type of work I did.

