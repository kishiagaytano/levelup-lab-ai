<div align="center">

# LevelUp Lab AI: Which Reset Works for You?

A proposal for helping gamers find the short recovery break that works for them.
With the player's consent, it would test safe 3 to 5 minute activities, measure how they feel and perform,
and learn one person at a time. This repository is the interactive pitch website.

[![Website](https://img.shields.io/badge/Website-live-2F7FF0?style=flat-square&logo=githubpages&logoColor=white)](https://kishiagaytano.github.io/levelup-lab-ai/)
![Status: concept](https://img.shields.io/badge/Status-concept_proposal-F5C542?style=flat-square)
![HTML, CSS and JavaScript](https://img.shields.io/badge/Built_with-HTML_%2B_CSS_%2B_JavaScript-E34F26?style=flat-square&logo=html5&logoColor=white)
![Dependencies: none](https://img.shields.io/badge/Dependencies-none-16A34A?style=flat-square)
![Hosting](https://img.shields.io/badge/Hosting-GitHub_Pages-475569?style=flat-square&logo=github&logoColor=white)

*Go Healthy with Taiwan 2026 · Team ESTATYX, FEU Institute of Technology · Metro Manila, Philippines*

</div>

---

## Overview

| | |
|---|---|
| **The problem** | Gamers are told to "take a break", but nobody checks whether that break helped them. Few schools, cafés or youth programmes have sports-science staff. |
| **The idea** | Compare safe recovery options within the same player, and recommend the one that helps that person most. |
| **The method** | Small repeated tests on one person, known as an **N-of-1** approach. |
| **The pilot** | A proposed 12 months, 8 Metro Manila sites and 1,000 consenting players. |
| **The budget** | An estimated USD 180,000, with 60% going to Taiwanese health and fitness technology. |
| **The safeguard** | Consent first, no wearable needed, no diagnosis, and a person always decides. |

> **What this repository is:** a website that presents the proposal. The experiment engine is a design and has not been built. No pilot has run, no participant data has been collected, and no partner has agreed to take part.

Diagram colours:
![Player](https://img.shields.io/badge/Player-475569?style=flat-square)
![Engine](https://img.shields.io/badge/Engine-2563EB?style=flat-square)
![Activity](https://img.shields.io/badge/Activity-16A34A?style=flat-square)
![Human decision](https://img.shields.io/badge/Human_decision-FF9900?style=flat-square)

---

## Demo

Recorded from the [live website](https://kishiagaytano.github.io/levelup-lab-ai/).

![LevelUp Lab AI website: the learning loop, an example player, the pilot plan and the budget](docs/demo/levelup-lab-ai-demo.gif)

The player dashboard in the demo is a **mock-up**. Its numbers are examples, not results.

---

## How it would work

```mermaid
flowchart TB
    C["Consent<br/>voluntary, can be withdrawn"] --> B["1 · Baseline<br/>comfort, fatigue, optional tests"]
    B --> S["2 · Choose<br/>the engine picks a safe option to test"]
    S --> O{{"Player accepts,<br/>swaps or declines"}}
    O --> P["3 · Perform<br/>a 3 to 5 minute reset between games"]
    P --> M["4 · Measure<br/>how the player feels and performs"]
    M --> L["5 · Learn<br/>update that player's own model"]
    L -->|next cycle| S
    L --> R["Suggested reset<br/>for this player"]
    R --> H{{"Player, coach or<br/>professional decides"}}

    classDef ply fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef eng fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef act fill:#16A34A,stroke:#166534,color:#FFFFFF
    classDef hum fill:#FF9900,stroke:#B36B00,color:#111827

    class C,B,M ply
    class S,L,R eng
    class P act
    class O,H hum
```

### The eight options

| Movement | Rest |
|---|---|
| Brisk walk | Hydration break |
| Light cycling | Eye rest |
| Mobility routine | Breathing |
| Short low-impact resistance | Passive rest |

### General advice compared with this approach

| General advice | LevelUp Lab AI |
|---|---|
| The same rule for everyone | One answer per person |
| The outcome is not measured | Voluntary outcomes are measured |
| Can't tell who it fails for | Notices when an option isn't helping and tries another |
| Never improves with use | Learns from each consented cycle |

---

## Pilot plan

| Months | Phase | Main work |
|:-:|---|---|
| 1 to 3 | **Design and safeguards** | Consent, privacy review, referral steps, ethics clearance, site agreements |
| 3 to 6 | **Build and localise** | First engine, offline workflow in English and Filipino, device integration |
| 6 to 11 | **Pilot** | 8 sites, trained facilitators, monthly safeguarding checks |
| 11 to 12 | **Evaluate and scale** | Results report, open protocol library, cost review |

| Proposed site type | Sites | Participants |
|---|:-:|:-:|
| University campuses | 5 | 700 |
| Gaming cafés | 2 | 220 |
| Local government youth programme | 1 | 80 |
| **Total** | **8** | **1,000** |

At least 30% of participants would follow the route that needs no wearable.

### Budget estimate

| Item | Taiwan solutions | Philippine delivery |
|---|--:|--:|
| Smart fitness and recovery equipment | $45,000 | |
| Health platform integration and licensing | $25,000 | |
| Shared devices and optional wearables | $20,000 | |
| Technical onboarding and knowledge transfer | $10,000 | |
| Optional contactless-signal integration | $8,000 | |
| Engine development and localisation | | $25,000 |
| Local delivery and training | | $20,000 |
| Privacy, safeguarding, evaluation and referral | | $15,000 |
| Project management and communications | | $7,000 |
| Contingency | | $5,000 |
| **Total: USD 180,000** | **$108,000 (60%)** | **$72,000 (40%)** |

That is about $180 per participant and $22,500 per site. All pilot and budget figures are planning estimates.

---

## Safety and trust

| Rule | What it means |
|---|---|
| **Consent first** | Players opt in and can withdraw at any time. |
| **Parental consent** | Required for every participant under 18. |
| **No wearable needed** | There is a full route with no device. |
| **Privacy by design** | Collect little, limit who can see it, and delete it on request. |
| **No diagnosis** | Wellness decision support only. |
| **No automatic benching** | The system never removes a player from competition. |
| **Referral** | Clear steps for pain or mental-health distress. |

The proposal requires a review under the Philippine Data Privacy Act (RA 10173) and ethics clearance at each host campus **before** any data is collected.

---

## Running the website

> **Prerequisites:** a modern browser. There is nothing to install or build.

<details open>
<summary><b>1 · Open it</b></summary>

Visit the [live website](https://kishiagaytano.github.io/levelup-lab-ai/), or get a copy:

```bash
git clone https://github.com/kishiagaytano/levelup-lab-ai.git
cd levelup-lab-ai
```

Then double-click `index.html`.
</details>

<details>
<summary><b>2 · Run it on a local server</b> (optional)</summary>

```bash
python -m http.server 8000
```

Open http://localhost:8000.
</details>

<details>
<summary><b>3 · Publish changes</b></summary>

GitHub Pages serves the site from the root of `main`, so a merged change goes live after a short wait.
</details>

### What you can click

| Section | Interaction |
|---|---|
| **Big Idea** | Choose a numbered step on the wheel to read about it. It also works with the keyboard. |
| **Journey** | Select a recovery option to highlight it. |
| **Budget** | Point at a slice of the chart to see its amount. |

---

## Design notes

| Decision | Reason |
|---|---|
| **One file, no libraries** | It opens anywhere, even offline, with nothing to update. |
| **Charts drawn in the page** | They stay sharp at any size and need no chart service. |
| **Disclaimers beside the claims** | Targets, estimates and mock-ups are labelled where they appear. |
| **Reduced motion is respected** | Animations stop for visitors who ask for that on their device. |

---

## Limits

| Limit | What it means |
|---|---|
| **Concept stage** | There is no working engine, app or model in this repository. |
| **No results yet** | Every percentage in the example player view is made up for illustration. |
| **No confirmed partners** | Companies and institutions named on the website are intended targets only. |
| **The idea could be wrong** | The website asks whether to publish the result even if most players do best with the same option. |

---

## Project structure

```text
levelup-lab-ai/
├── index.html      the website: content, styles, charts and interactions
├── home.html       earlier copy of the same page
├── docs/demo/      demo recording
└── README.md
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Sections look empty at first | They appear as you scroll. Scroll down, or turn on reduced motion. |
| A published change isn't showing | Wait a few minutes, then refresh with Ctrl+F5. |
| Edits to `home.html` don't change the site | The site's front page is `index.html`. |

---

<div align="center">

**Built with** HTML · CSS · JavaScript · SVG · [GitHub Pages](https://pages.github.com/)

LevelUp Lab AI offers wellness decision support only. It does not diagnose or replace professional care.

No licence has been declared, so all rights are reserved.

</div>
