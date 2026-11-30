# Flight Ticketing & Real-Time Price Monitoring Automation

## Project Overview

**Industry:** Travel Technology / Aviation  
**Category:** Python Automation / Telegram Bots / Browser Automation / PDF Generation  
**Technologies:** Python, Telegram Bot API, Playwright, Selenium, PDF Generation  
**Role:** Python Automation Developer — Design, Implementation, and Maintenance

## 1. Overview

This case study covers two independent automation solutions developed for travel-related businesses.

Both projects focused on eliminating repetitive manual tasks and delivering time-sensitive information through automated workflows.

The first solution automated flight ticket document generation, while the second monitored flight prices and notified users when prices changed.

---

## 2. Project A — Automated Flight Ticket Generation

### Business Challenge

A travel agency regularly sold flight tickets through its physical office.

The manual ticket issuance process could take up to 30 minutes per customer because staff needed to collect passenger and flight information and prepare the final ticket document.

The agency wanted a faster process that would allow employees to generate and deliver a formatted PDF ticket immediately after entering the required information.

### Solution

I developed a Telegram bot that automated the ticket generation workflow.

The agency provided an existing PDF ticket template containing the required layout and airline branding.

The bot collected the necessary information through Telegram and generated a personalized PDF ticket using the supplied template.

### Workflow

```text
Employee Opens Telegram Bot
          |
          v
Enter Flight Information
          |
          v
Enter Passenger Information
          |
          v
Select Airline
          |
          v
Retrieve Airline Branding
          |
          v
Populate PDF Template
          |
          v
Generate Final Ticket
          |
          v
Deliver PDF Through Telegram
```

### Key Features

- Telegram-based data collection.
- Structured passenger and flight information input.
- Airline-specific information and branding.
- Automated PDF generation using an existing template.
- Immediate document delivery through Telegram.

### Business Value

The solution transformed a time-consuming document preparation process into an automated workflow.

It reduced the operational steps required to issue tickets and allowed agency staff to deliver the generated document without manually preparing each ticket.

---

## 3. Project B — Real-Time Flight Price Monitoring

### Business Challenge

Flight prices can change frequently, making manual monitoring inefficient for customers who want to purchase tickets at a preferred price.

The objective was to create an automated monitoring system that could continuously check a selected flight route and notify users when its displayed price changed.

### Solution

I developed a Telegram bot integrated with browser automation using Playwright.

Users submitted a flight search URL through the bot.

The automation system then accessed the corresponding website, periodically refreshed the page, and monitored the displayed flight information and prices.

When a price change was detected, the bot sent a Telegram notification containing the relevant flight information and a direct purchase link.

### Workflow

```text
User Submits Flight URL
          |
          v
Telegram Bot Receives Request
          |
          v
Playwright Opens Flight Website
          |
          v
Extract Current Flight Price
          |
          v
Store Previous Price
          |
          v
Periodically Refresh Page
          |
          v
Compare Current and Previous Price
          |
          v
Price Changed?
       /     \
      No      Yes
      |        |
      v        v
   Continue  Send Telegram
   Monitoring Notification
                 |
                 v
          Include Flight Details
          and Purchase URL
```

### Key Features

- Telegram-based monitoring requests.
- Playwright browser automation.
- Automated page refresh and price extraction.
- Price change detection.
- Telegram notifications.
- Flight information and purchase URL delivery.

### Business Value

The system eliminated the need for users to repeatedly check flight websites manually.

It provided automated price monitoring and delivered relevant updates directly through Telegram, allowing users to react to price changes more quickly.

---

## 4. Technical Responsibilities

Across both projects, my responsibilities included:

- Designing automation workflows.
- Developing Telegram bot interactions.
- Implementing browser automation.
- Collecting and processing flight-related information.
- Generating structured PDF documents.
- Implementing automated notification workflows.
- Integrating multiple components into practical business tools.

## 5. Engineering Perspective

These projects demonstrate two complementary applications of Python automation in the travel industry:

1. **Operational Automation:** Transforming manual business processes into structured, automated workflows.
2. **Information Monitoring:** Continuously collecting external information, detecting changes, and delivering notifications.

They demonstrate practical experience in building automation systems that interact with external websites, process structured information, generate business documents, and communicate results through Telegram.

**Core Capabilities Demonstrated:**

- Python Development
- Telegram Bot Development
- Playwright Automation
- Selenium Automation
- Web Data Extraction
- PDF Generation
- Automated Notifications
- Workflow Automation
- External Website Integration
