# Phishing Email Analysis

A beginner cybersecurity project that analyses five real emails, marks the warning signs, and turns the findings into a checklist, a safe reporting process and a one-page staff awareness guide.

> **Safety note:** No link was clicked and no attachment was opened at any point. All screenshots have names, email addresses and other personal details hidden.

## Project goals

- Learn to examine sender addresses, links, wording and email headers
- Recognise social engineering tricks such as urgency, flattery and fake rewards
- Document findings clearly with annotated screenshots
- Teach non-technical staff how to spot and report suspicious messages

## Repository structure

```
phishing-email-analysis/
├── README.md
├── report/
│   ├── Phishing-Email-Analysis-Report.pdf
│   └── Phishing-Email-Analysis-Report.docx
├── screenshots/
│   ├── email-1-titan-hiring-annotated.png
│   ├── email-2-job-list-annotated.png
│   ├── email-3-dev-community-annotated.png
│   ├── email-4-cyberwarfare-annotated.png
│   └── email-5-nexlevr-offer-annotated.png
├── checklist/
│   └── warning-signs-checklist.md
├── reporting-process/
│   └── safe-reporting-process.md
└── awareness-guide/
    └── staff-awareness-guide.pdf
```

| Folder | Contents |
| --- | --- |
| `report/` | Full analysis of all five emails, summary table and verdicts |
| `screenshots/` | Annotated, redacted screenshots with numbered markers matching the report |
| `checklist/` | Yes/no warning signs checklist grouped by sender, links, content and request |
| `reporting-process/` | Step-by-step process for reporting and responding to suspicious emails |
| `awareness-guide/` | One-page guide written for non-technical staff |

## Emails analysed

| # | Email | Sender domain | Verdict | Risk |
| --- | --- | --- | --- | --- |
| 1 | Titan hiring (Unstop) | unstop.news | Genuine promotional | Low |
| 2 | Job list (Unstop) | unstop.news | Genuine promotional | Low to medium |
| 3 | Sentry challenge (DEV Community) | dev.to | Genuine newsletter | Low |
| 4 | Christmas certifications (CyberWarFare) | cyberwarfare.live | Suspicious spam | Medium |
| 5 | Offer letter (NEXLEVR) | nexlevr.app | Suspicious, provisional | Medium to high |

Email 5 is rated provisionally because only the top of the message was captured.

## Method

Each email was checked in the same order, without clicking or opening anything:

1. **Sender:** display name versus real address and domain
2. **Authentication:** SPF, DKIM and DMARC results ("Show original" in Gmail)
3. **Greeting:** personal or generic
4. **Wording:** urgency, flattery, rewards or threats
5. **Request:** passwords, OTPs, payments, documents or fees
6. **Links and attachments:** noted, never opened
7. **Verdict:** rating, confidence and the social engineering trick used

**Key lesson:** passing SPF, DKIM and DMARC proves who sent an email, not that its content is honest.

## Key takeaways

- Real organisations never ask for OTPs or passwords by email.
- Unexpected offers, prizes and attachments deserve extra caution.
- Unusual sender domains (`.app`, `.live`, `.news`) should be checked independently.
- Report quickly through the official channel; speed matters more than certainty.

## How to use this repository

1. Read the report in `report/` for the full analysis.
2. Use `checklist/warning-signs-checklist.md` when you receive a suspicious message.
3. Follow `reporting-process/safe-reporting-process.md` to report it safely.
4. Share `awareness-guide/staff-awareness-guide.pdf` with colleagues.

## Privacy

Do not commit original screenshots, `.eml` files or raw email headers. Only redacted images belong in `screenshots/`.

## Tools used

- Gmail ("Show original" for headers)
- Canva, Google Slides or Paint for screenshot annotation
- Google Docs for the report and guide

## Disclaimer

This project is for learning only. Verdicts are based on the visible content of each email and may change if more information is found.

## Author

Suraj Pun Magar
