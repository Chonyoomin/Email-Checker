# Email Checker

## What it is

Email Checker is an experimental web app for spotting signs of phishing and scams
in individual emails. It runs the LAYA model on your computer and shows an
uncalibrated score out of 100, with separate indicators for credential theft,
impersonation, payment fraud, and pressure tactics.

## When to use it

Use it to take a closer look at a suspicious login alert, invoice, or payment
request. The preview shows the extracted message text and link destinations.
The app leaves linked websites and attachments unopened.

Paste or import an email offline after setup. Optional read-only Gmail access
requires an internet connection to retrieve messages.

Treat a low score as inconclusive. The baseline detected 4 of 12 source-labeled
phishing messages at the evaluation cutoff. [Known limitations](docs/KNOWN_LIMITATIONS.md)

## How to use it

For first-time setup, run these commands from the project folder in PowerShell
with 64-bit Python 3.14. Setup needs internet and downloads about 843 MB of model
weights plus configuration files.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-dev.lock
.\.venv\Scripts\python -m pip install --no-deps --no-build-isolation -e .
.\.venv\Scripts\python -m bad_email_check.setup_checkpoint
```

Start the app with these two commands each time.

```powershell
$env:EMAIL_CHECK_CHECKPOINT_PATH = 'checkpoints/laya-english'
.\.venv\Scripts\python -m bad_email_check
```

1. Open [127.0.0.1:8000](http://127.0.0.1:8000) and wait for **Local model ready**.
2. Choose **Paste text** or **Import .eml** and select **Preview email**. In the
   **Gmail** tab, use **Connect Gmail**, then **Refresh list**, and select a
   message to preview it. [Gmail setup](docs/GMAIL_SETUP.md)
3. Select **Scan email** to see the assessment. Press **Ctrl+C** in PowerShell
   when you want to stop the app.

[Full setup and verification](docs/SETUP.md) · [Docker setup](docs/DOCKER.md)

## Pipeline flow

### Preview and scan

```mermaid
flowchart TD
    paste["Pasted text"] --> extract["Extract text, headers, and link destinations"]
    eml["Imported .eml"] --> extract
    gmail["Selected Gmail message"] --> fetch["Retrieve via read-only Gmail API"]
    fetch --> extract
    extract -->|Preview| preview["Show message evidence and warnings"]
    extract -->|Scan| status{"Extraction status"}
    status -->|Complete| coverage{"Full input fits 2,048 tokens?"}
    status -->|Incomplete| review["Needs review · no score"]
    status -->|Failed| failed["Assessment failed · no score"]
    coverage -->|Yes| laya["Assess with local LAYA"]
    coverage -->|No| review
    laya --> validate["Validate estimates and coverage"]
    laya -->|Inference error| failed
    validate -->|Incomplete coverage| review
    validate -->|Invalid output| failed
    validate -->|Valid and complete| result["Show overall score and separate indicators"]
```

The token limit includes the model's questions. LAYA makes one overall judgment
for the score and four separate judgments for the indicators.

### Optional feedback

If you know the email is malicious, use **Report a malicious email** when you see
**Experimental assessment** or **Needs review**. The app saves the email content
locally only with your consent. Reports require verification before any future
training. [Feedback and deletion](docs/FEEDBACK.md)

```mermaid
flowchart LR
    report["Report a malicious email"] --> consent["Consent to save the extracted email"]
    consent --> submit["Submit malicious example"]
    submit --> feedback["Save locally as unverified feedback"]
```
