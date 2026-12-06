# BriefReady — The Scope Intelligence Engine

> Transform vague client requests into clear, structured, and actionable project scopes.
## Overview

**BriefReady** is an intelligent project scope analysis platform designed to help freelancers, developers, agencies, startups, and project teams identify unclear requirements before development begins.

Client briefs often contain vague descriptions, missing details, contradictory instructions, and hidden assumptions. These issues can lead to misunderstandings, scope creep, project delays, and unexpected changes.

BriefReady transforms unstructured project briefs into organised project documentation by identifying requirements, highlighting ambiguities, generating clarification questions, drafting acceptance criteria, and maintaining a record of project decisions.

The goal is simple:

**Understand the scope before building the solution.**

## Problem Statement

Project requirements are frequently communicated through informal messages, documents, and incomplete descriptions.

Development teams may begin implementation without having clear answers to important questions:

- What exactly needs to be developed?
- Which requirements are confirmed?
- What information is missing?
- Are there contradictory instructions?
- What assumptions are being made?
- How will project completion be evaluated?
- What happens when the client changes the scope?

Traditional requirement documentation often relies on manual analysis. BriefReady aims to make this process more structured, transparent, and traceable.

## Key Features

### 1. Project Dashboard and Brief Intake

- Create and manage project workspaces.
- Enter project details and client information.
- Submit the original project brief.
- Review project scope information in one workspace.

### 2. Scope X-Ray

Analyses the submitted brief and helps identify:

- Unclear requirements.
- Missing information.
- Contradictory instructions.
- Potential assumptions.
- Important scope-related risks.

Findings can include supporting source text, explanations, potential impact, and suggested next steps.

### 3. Requirements Management

- Extract requirements from the submitted brief.
- Organise them into a structured list.
- Review and edit extracted requirements.
- Track requirements that need confirmation.

### 4. Clarification Copilot

Generates questions to help resolve unclear requirements.

Questions can be prioritised according to their importance and may include:

- Missing payment gateway details.
- Unclear notification requirements.
- Contradictory launch conditions.
- Undefined business rules.

Users can record answers and use them to update requirements or log project decisions.

### 5. Scope Change Simulator

Helps examine proposed changes against the existing project scope.

It can highlight potentially affected requirements, dependencies, questions, and acceptance criteria.

The simulator is intended for qualitative impact analysis. It does not guarantee project cost or delivery-time estimates.

### 6. Definition of Done

Generates draft acceptance criteria from extracted requirements.

These criteria help teams define what successful completion should look like. Generated criteria should be reviewed and approved by the relevant stakeholders.

### 7. Decision Ledger

Maintains a record of important project decisions and recorded actions.

This helps teams understand how clarification answers and scope-related decisions influence the project.

### 8. Living Project Brief

Consolidates project information into a structured document containing:

- Project overview.
- Original source brief.
- Extracted requirements.
- Open clarification questions.
- Recorded decisions.
- Acceptance criteria.
- Scope change information.

The document can be exported as a PDF.

## Demonstration Scenario: Glow & Go Online Store

BriefReady was demonstrated using a fictional skincare e-commerce project.

### Sample Client Brief

"Create an online store for our skincare company. Customers can browse products, create accounts, add products to a cart, and pay securely. Send notifications when an order is placed. Admins can manage products, stock, and orders. The store should be easy to use on mobile and launch in six weeks. At launch, we will sell only in India. Customers in other countries must be able to place orders on day one."

### What BriefReady Identifies

The platform extracts requirements such as:

- Product browsing.
- User accounts.
- Shopping cart.
- Secure checkout.
- Order notifications.
- Admin management.
- Mobile usability.
- Six-week launch timeline.
- India-only launch.
- International ordering.

### Critical Finding

The brief contains a contradiction:

- The business says it will sell only in India at launch.
- It also requires customers in other countries to place orders on day one.

BriefReady highlights this as a high-priority clarification because it affects international shipping, currency, and localisation requirements.

### Illustrative Clarification

For the demonstration, the following fictional answer was used:

"For launch, customers in India only can place orders. International ordering is out of scope for day one."

This demonstrates how a clarification can be recorded and used to update the project scope.

**Note:** This is a fictional demonstration answer, not an actual client confirmation.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Deployment | Vercel |
| Server-side API | Node.js serverless function |
| AI integration | Google Gemini API |
| Browser persistence | localStorage |
| PDF generation | jsPDF |

Gemini integration is optional and may be unavailable intermittently. AI-generated analysis should be reviewed before being treated as a confirmed project requirement.

## Application Workflow

1. Create a new project.
2. Enter the original client brief.
3. Analyse the brief using Scope X-Ray.
4. Review extracted requirements.
5. Resolve important clarification questions.
6. Record decisions.
7. Generate and review acceptance criteria.
8. Simulate proposed scope changes.
9. Review the Living Project Brief.
10. Export the project documentation as PDF.

## Live Application

**Deployed application:**

https://briefready-akmv.vercel.app

**GitHub Repository:**

https://github.com/mahithaamyleshkumar/BriefReady

## Running Locally

### Prerequisites

- Node.js installed.
- npm installed.
- Git installed.

### Step 1: Clone the repository

```bash
git clone https://github.com/mahithaamyleshkumar/BriefReady.git
```

### Step 2: Navigate to the project

```bash
cd BriefReady
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Configure environment variables

If Gemini integration is enabled in your version, create a `.env` file and configure the required API key using the environment variable expected by the server-side implementation.

Example:

```env
GEMINI_API_KEY=your_api_key_here
```

Never commit API keys or other secrets to GitHub.

### Step 5: Start the application

Use the development command defined in your `package.json`.

For example, if the project uses Vite:

```bash
npm run dev
```

If your repository uses a different start command, follow the scripts specified in `package.json`.

## Current Limitations

- Gemini AI availability may be intermittent.
- Extracted requirements and generated findings require human review.
- Browser-local storage does not provide confirmed cross-device synchronisation.
- Generated acceptance criteria may require refinement.
- The Living Project Brief export has a known recorded-decisions rendering issue that requires correction and retesting.
- No formal user-study results or guaranteed AI accuracy claims are made.

## Future Improvements — Round 3

### 1. Advanced Evidence-Backed Requirement Intelligence

Improve requirement classification and source traceability, with better identification of assumptions, missing requirements, ambiguities, and contradictions.

### 2. Intelligent Scope Change Impact Analysis

Introduce dependency-aware analysis to identify how proposed changes affect requirements, decisions, questions, and acceptance criteria.

### 3. Living Project Specification and Version History

Improve PDF export reliability, introduce version tracking, preserve decision history, and allow teams to compare scope changes over time.

## Project Vision

BriefReady aims to make project planning more transparent, structured, and reliable.

Instead of allowing unclear requirements to become development problems, it helps teams identify questions, understand risks, and establish a shared understanding of the project before implementation begins.


---

*Built as a hackathon project by Chaos Duo.*
