# AI Gmail Automation (n8n)

An end-to-end automated B2B cold email outreach pipeline built with **n8n**, **Google Sheets**, **Google Drive**, and **Google Gemini (Flash 2.5)**. The workflow filters pending leads, generates context-aware personalized emails using AI, attaches relevant documents, dispatches messages via Gmail, and updates tracking records automatically to prevent duplicates.

<img width="1188" height="727" alt="image" src="https://github.com/user-attachments/assets/e6200229-3368-4540-8565-97dbe32682ac" />

## Workflow Overview

The workflow executes a sequential, stateful pipeline to ensure data integrity and personalized communication:

1. **Time Trigger:** Initiates the outreach workflow on a scheduled interval.
2. **Data Retrieval (Google Sheets):** Fetches lead records where the `Status` column is set to `Not Sent`.
3. **AI Generation (Gemini Flash 2.5):** An AI Agent node processes each lead's `Name`, `Company`, and `Purpose` to craft a tailored subject line and personalized email body.
4. **Document Retrieval (Google Drive):** Downloads the required attachment file from Google Drive to include with the outgoing email.
5. **Email Dispatch (Gmail):** Sends the AI-generated message and retrieved attachment to the recipient's email address.
6. **Status Update (Google Sheets):** Updates the lead's row status to `Sent` immediately after delivery to prevent duplicate outreach.

## Tech Stack

- **n8n:** Workflow automation, node orchestration, and execution scheduling
- **Google Gemini (Flash 2.5):** Generative AI for context-aware subject lines and email copy
- **Google Sheets:** Lead database, status filtering, and delivery logging
- **Google Drive:** Cloud storage for dynamic email attachments
- **Gmail:** Email delivery via Google API

## Repository Contents

- `Gmail Automation - n8n.zip` — Exported n8n workflow package and demonstration files ready for import.
- `README.md` — Architecture overview, setup guide, and testing checklist.

## Setup & Installation

1. Download or clone this repository and extract `Gmail Automation - n8n.zip`.
2. Open your **n8n** instance (Cloud or Self-Hosted) and select **Import from File** to load the workflow JSON.
3. Configure credentials for:
   - **Google Sheets** (linked to a sheet with columns: `Name`, `Email`, `Company`, `Purpose`, `Status`)
   - **Google Drive** (pointing to your attachment document)
   - **Google Gemini API** (configured with `gemini-2.5-flash`)
   - **Gmail** (OAuth2 sender account)
4. Run a manual execution to verify node connections before activating the **Time Trigger**.

## Workflow Testing & Verification

Before enabling scheduled production runs, validate the pipeline using the following test cases:

| Test Case | Input / Condition | Expected Behavior |
| :--- | :--- | :--- |
| **1. Pending Lead Execution** | Row with valid email and `Status = Not Sent` | Gemini generates personalized copy, Drive fetches attachment, Gmail sends email, and Sheet updates to `Sent`. |
| **2. Duplicate Prevention** | Row with `Status = Sent` | Filtered out during the Data Retrieval step; no duplicate email is dispatched. |
| **3. Empty Queue Handling** | No rows marked `Not Sent` | Workflow completes cleanly with zero emails sent and no execution errors. |
| **4. Missing Lead Fields** | Row missing `Company` or `Purpose` | AI Agent falls back gracefully without crashing or outputting raw template placeholders (e.g., `[Company]`). |
| **5. Attachment Verification** | Valid Drive File ID | Received test email includes the intact, readable attachment file. |
