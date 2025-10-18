# n8n Lead Qualification Automation Workflow

**Enterprise-grade B2B lead qualification system with AI-powered intent classification, automatic CRM entry creation, and intelligent email routing.**

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Architecture & Design Choices](#architecture--design-choices)
3. [Features](#features)
4. [Setup Instructions](#setup-instructions)
5. [Workflow Execution Flow](#workflow-execution-flow)
6. [API Integrations](#api-integrations)
7. [Testing & Troubleshooting](#testing--troubleshooting)
8. [Monitoring & Maintenance](#monitoring--maintenance)

---

## Overview

This n8n workflow automates B2B sales lead qualification by:
- **Automatically extracting** lead details from Gmail
- **Intelligently classifying** leads using Groq LLM (free, fast inference)
- **Smart routing** based on intent level (High/Medium/Low)
- **Creating CRM entries** for high-intent prospects
- **Sending automated responses** tailored to each intent level
- **Tracking all leads** in Google Sheets
- **Notifying sales team** via Discord with instant alerts

**Result:** Sales teams spend time on qualified leads, not administrative tasks.

---

## Architecture & Design Choices

### Why This Approach?

#### 1. **Subflow-Based Categorization (Reusability)**
**Choice:** Extracted lead categorization into a separate, reusable subflow.

**Rationale:**
- Maintains the Single Responsibility Principle (SRP) from software engineering
- Allows the categorization logic to be called from multiple workflows without duplication
- Easy to update categorization rules in one place affecting all workflows
- Enables A/B testing of different LLM prompts by swapping subflows
- Scales horizontally—if you need lead enrichment later, you add a new subflow

**Implementation:**
```
Main Workflow → Call Subflow → Lead_Categorization_Subflow
                ↓
         Returns: {category, confidence, reasoning, key_signals}
```

#### 2. **Groq LLM Over OpenAI (Cost & Speed)**
**Choice:** Used Groq's free tier with Mixtral 8x7b model instead of OpenAI.

**Rationale:**
- **Zero cost:** Groq offers unlimited free requests (generous rate limits)
- **Speed:** 50+ tokens/sec vs. OpenAI's 5-10 tokens/sec = 10x faster
- **Sufficient quality:** Mixtral 8x7b is excellent for classification tasks
- **No cold starts:** Groq has no latency warmup like serverless functions
- **Privacy:** No data leaving your infrastructure for classifications

**Alternative:** If you need more complex reasoning, swap model to `llama-3-70b` (same free tier)

#### 3. **Dual Triggers: Gmail + Webhook**
**Choice:** Combined Gmail trigger with webhook for maximum flexibility.

**Rationale:**
- **Gmail trigger:** Automatic processing of real emails when they arrive
- **Webhook trigger:** Manual testing without waiting for test emails
- **Both active:** No need to toggle—webhook validates flow works before enabling email automation
- **Production ready:** Webhook can be used for CRM integrations later (e.g., receive leads from Zapier)

#### 4. **Switch Node for Intent Routing (vs. If-Else Chain)**
**Choice:** Used Switch node with 3 branches instead of nested If nodes.

**Rationale:**
- **Cleaner:** 3 parallel branches vs. nested conditionals = more readable
- **Better for 3+ conditions:** If nodes get messy with many branches
- **Performance:** All conditions evaluated once, not sequentially
- **Maintainability:** Easy to add 4th category (e.g., "VIP Intent") later

**Visual advantage:**
```
         High Intent ─→ CRM Entry
            ↙
      Route by Intent
            ↘
      Medium Intent ─→ Demo Email
            ↘
         Low Intent ─→ Resources Email
```

#### 5. **Google Sheets as Dual-Purpose CRM**
**Choice:** Used Google Sheets for both logging and high-intent CRM storage (separate sheets).

**Rationale:**
- **Zero cost:** No CRM subscription needed
- **Familiar interface:** Sales team already knows Google Sheets
- **Real-time sync:** Can be shared with team and viewed live
- **Simple:** Perfect for startups/SMBs; upgrade to Pipedrive when needed
- **Audit trail:** All historical data in one place with auto-timestamps

**Structure:**
- Sheet 1 ("All Logs"): Every lead attempt (useful for analytics)
- Sheet 2 ("High Intent CRM"): Qualified leads only (sales team focus)

#### 6. **HTML Email Templates with Different Visual Hierarchies**
**Choice:** Three distinct HTML email templates (purple/blue for high, green for medium, blue for low).

**Rationale:**
- **Visual consistency:** Color-coded responses match intent levels
- **Psychological trigger:** Purple/blue (urgent) for high intent, green (friendly) for medium, blue (informational) for low
- **Professional:** HTML emails look better than plain text, increase engagement
- **Mobile-responsive:** Uses inline CSS and table-based layout for Gmail/Outlook compatibility
- **Personalization:** Dynamically inserts lead name, company, and context

#### 7. **Error Handling via Error Trigger (vs. Try-Catch)**
**Choice:** Separate error trigger node that catches all failures.

**Rationale:**
- **Centralized:** One place to define error behavior (no repeated error handling)
- **Graceful degradation:** Continues processing even if Gmail fails; still logs and notifies
- **Alert mechanism:** Sends admin email on failure for manual intervention
- **Observability:** Error logs help identify API issues or data problems

**Error Flow:**
```
Groq API Timeout → Error Trigger → Send Alert Email → Log Error
```

#### 8. **Code Nodes for Data Transformation**
**Choice:** Used JavaScript code nodes (not complex) for data merging and parsing.

**Rationale:**
- **Flexibility:** Combine data from multiple sources easily
- **Type safety:** Handle null/undefined values gracefully
- **Simplicity:** Faster than creating complex workflows for data ops
- **Debug-friendly:** Can add `console.log()` for troubleshooting

**Example:**
```javascript
// Merges extraction + categorization without duplicating data
return {
  ...leadData,          // Spreads all email fields
  ...categorizationData, // Adds LLM results
  timestamp: new Date().toISOString() // Adds server timestamp
}
```

#### 9. **Discord Over Slack (Accessibility)**
**Choice:** Used Discord webhook (free tier) instead of Slack (paid after 10k messages/month).

**Rationale:**
- **Forever free:** Discord webhooks have no message limits
- **Same features:** Rich embeds, formatted messages, color-coded alerts
- **Team collaboration:** Free to add unlimited users to Discord server
- **Bot permissions:** Easier to configure than Slack
- **Webhook simplicity:** No app credentials needed, just URL

**Note:** Code is generic enough to swap for Slack with minimal changes.

#### 10. **Confidence Score as Decimal (0-1) vs. Percentage (0-100)**
**Choice:** Stored as decimal in subflow, converted to percentage in Discord message.

**Rationale:**
- **Database standard:** Decimals are standard for probability/confidence in databases
- **Google Sheets:** Easier to use in formulas (e.g., `=IF(confidence > 0.8, ...`)
- **Human-readable:** Discord shows "85%" not "0.85" for clarity
- **Conversion:** Simple `* 100` in templates

---

## Features

### Core Features
1. **Automatic Lead Extraction**
   - Name, email, company, subject, message body
   - Works with both Gmail and webhook input
   - Handles missing fields gracefully

2. **AI-Powered Intent Classification**
   - High Intent: Budget, timeline, urgency, decision-makers mentioned
   - Medium Intent: Generic interest, exploring options
   - Low Intent: Information gathering, competitor research
   - Confidence score (0-100%)
   - Reasoning explanation for each classification

3. **Smart Routing**
   - High Intent → CRM entry creation + priority email
   - Medium Intent → Demo-focused email
   - Low Intent → Resource-focused nurture email

4. **Automated Responses**
   - HTML-formatted emails
   - Personalized greetings
   - Call-to-action aligned with intent level
   - Professional footer with company details

5. **Lead Tracking**
   - All leads logged to central Google Sheet
   - High-intent leads tracked separately for sales team
   - Timestamps, confidence scores, and reasoning preserved

6. **Team Notifications**
   - Discord alerts with color-coded embeds
   - Lead summary with key signals
   - Immediate action flags for high-intent leads

7. **Error Resilience**
   - Graceful error handling
   - Admin notifications on failures
   - Workflow continues even if one step fails

### Bonus Features Implemented
- Subflow for reusable lead categorization
- Webhook trigger for manual testing
- Error handling with retry capability
- Code-based data transformation
- Confidence scoring system

---

## Setup Instructions

### Prerequisites
- n8n instance (self-hosted or n8n Cloud)
- Gmail account with API access
- Google Sheets document
- Groq API key (free)
- Discord server/webhook

---

### Step 1: Get Groq API Key

1. Visit https://console.groq.com
2. Sign up (free, no credit card required)
3. Go to **API Keys** section
4. Click **Create API Key**
5. Copy and save the key securely
6. In n8n: Create new credential → Groq API → Paste key

**Model:** Use `openai/gpt-oss-120b` in LangChain (maps to Mixtral 8x7b)
**Rate limits:** 30 requests/min, 6000 tokens/min (sufficient for this use case)

---

### Step 2: Setup Gmail API

1. Go to https://console.cloud.google.com
2. Create new project: "Lead Qualification Bot"
3. Search for **Gmail API** → Enable it
4. Go to **OAuth Consent Screen** → External
5. Add scopes:
   - `https://www.googleapis.com/auth/gmail.modify`
   - `https://www.googleapis.com/auth/gmail.send`
   - `https://www.googleapis.com/auth/gmail.readonly`
6. Create **OAuth 2.0 Client ID** (Desktop app)
7. In n8n: Create new credential → Gmail → Authenticate with Google

---

### Step 3: Create Google Sheets for Lead Tracking

1. Go to https://sheets.google.com
2. Create new sheet: **"Lead Qualification Tracker"**
3. Create these sheets (tabs):
   - **All Logs** (columns: timestamp, sender_name, sender_email, subject, category, confidence, key_signals, reasoning)
   - **High Intent CRM** (columns: timestamp, name, email, subject, message, category, confidence, key_signals, status)

4. In n8n credentials: Create Google Sheets credential and authenticate

---

### Step 4: Setup Discord Webhook

1. Go to your Discord server
2. Create channel: **#sales-leads**
3. Right-click channel → **Edit Channel** → **Integrations** → **Webhooks**
4. Click **New Webhook**
5. Name: "Lead Qualifier Bot"
6. Copy **Webhook URL**
7. In n8n HTTP node: Paste URL in the workflow

---

### Step 5: Import Workflows in n8n

**Import Subflow First:**
1. In n8n: Go to **Workflows**
2. Click **Import** → Paste `Lead_Categorization_Subflow` JSON
3. Click **Import** → Give it a name
4. Connect credentials (Groq API)
5. Click **Save**

**Then Import Main Workflow:**
1. Click **Import** → Paste main workflow JSON
2. Click **Import**
3. Connect all credentials:
   - Gmail (x2 for triggers and sending)
   - Google Sheets (x2)
   - Groq API (already connected to subflow)
   - Discord webhook URL (already in HTTP node)
4. Update admin email in error handler (line: `sendTo: "admin@company.com"`)
5. Click **Save** and **Activate**

---

### Step 6: Test with Webhook

**Get Your Webhook URL:**
1. In main workflow, click **Webhook Trigger** node
2. Copy the full webhook URL from node settings

**Test Request:**
```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sarah Johnson",
    "email": "sarah@techcorp.com",
    "company": "TechCorp Inc",
    "subject": "Sales Automation Solution Inquiry",
    "message": "Hi, we are looking to implement a sales automation platform for our 200-person team. We need something by Q1 with a $150k budget. Can you help? Our CTO and VP Sales will be involved in the decision."
  }'
```

**Expected Results:**
- Lead appears in Google Sheets "All Logs"
- Lead appears in "High Intent CRM"
- Email sent to sarah@techcorp.com with high-intent template
- Discord notification in #sales-leads
- Webhook response shows success

---

## Workflow Execution Flow

### Happy Path (High Intent Lead)

```
1. Email arrives in Gmail
   ↓
2. Gmail Trigger fires (every minute check)
   ↓
3. Extract Lead Details (Name, Email, Subject, Message)
   ↓
4. Call Lead Categorization Subflow
   - Groq LLM analyzes: "200 people, Q1, $150k budget"
   - Returns: {category: "High Intent", confidence: 0.92, ...}
   ↓
5. Merge Results (Combine extraction + categorization)
   ↓
6. Log to Google Sheets "All Logs"
   ↓
7. Route by Intent Level → HIGH INTENT PATH
   ↓
8. Create CRM Entry in "High Intent CRM" sheet
   ↓
9. Send High Intent Response Email
   - Template: Purple header, "Priority Lead" badge
   - Message: "Team connecting within 24 hours"
   ↓
10. Send Discord Notification
    - Color: Purple (5814783 = high intent)
    - Fields: Name, Email, Category, Confidence, Reasoning
    ↓
11. Webhook Response (if triggered via webhook)
    - Returns: {success: true, action: "CRM Entry Created"}
```

### Medium Intent Path

```
1-7. Same as above
   ↓
8. Route by Intent Level → MEDIUM INTENT PATH
   ↓
9. Send Medium Intent Response Email
   - Template: Green header, "Demo" focus
   - Message: "15-minute screen share + Q&A"
   ↓
10. Send Discord Notification (Green color: 6065827)
   ↓
11. Webhook Response
```

### Low Intent Path

```
1-7. Same as above
   ↓
8. Route by Intent Level → LOW INTENT PATH
   ↓
9. Send Low Intent Response Email
   - Template: Blue header, "Resources" focus
   - Message: Demo video, trial signup links
   ↓
10. Send Discord Notification (Blue color: 6905473)
   ↓
11. Webhook Response
```

### Error Path

```
If Groq API times out:
   ↓
Error Handler catches error
   ↓
Send Error Alert Email to admin@company.com
   ↓
Log error details with timestamp
   ↓
Alert includes: Error message, description, timestamp
```

---

## API Integrations

### Groq LLM (Free Tier)

**Endpoint:** `openai/gpt-oss-120b` (LangChain node)
**Model:** Mixtral 8x7b Instruct
**Cost:** $0
**Rate Limits:** 
- 30 requests/minute
- 6000 tokens/minute
- Concurrent: 5 requests

**Why Groq?**
- 10x faster than OpenAI
- Free tier never expires
- Perfect for categorization (low complexity)

**Fallback:** If Groq times out, error handler catches and alerts admin

### Gmail API

**Scopes:**
- `gmail.modify` - Mark as read, archive
- `gmail.send` - Send automated responses
- `gmail.readonly` - Read email content

**Rate Limits:** 
- 250 quota units/second
- 1 million quota units/day

**Note:** This workflow uses ~5-10 quota units per lead (well within limits)

### Google Sheets API

**Operations:**
- Append rows to tracking sheets
- No deletion (for audit trail)

**Rate Limits:** 
- 300 requests/minute per project
- 60 requests/minute per user

**Note:** Workflow batches all data into single append operation

### Discord Webhook

**Method:** POST JSON
**Rate Limits:** 
- 10 requests/minute per webhook
- No daily limit

**Note:** Can handle thousands of leads/day without hitting limits

---

## Testing & Troubleshooting

### Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| "Groq API Error" | API key invalid or expired | Check key at console.groq.com; regenerate if needed |
| "Gmail auth failed" | OAuth token expired | Re-authenticate Gmail credential in n8n |
| "Google Sheets permission denied" | Service account not shared | Share sheet with service account email (in creds) |
| "Discord webhook not found" | URL typo or webhook deleted | Copy fresh URL from Discord server |
| "Lead not appearing in sheets" | Network delay or quota exceeded | Check Google Sheets quota; wait 30 seconds and retry |
| "Email not sending" | Gmail out of quota or auth issue | Check Gmail API quota at console.cloud.google.com |
| "Subflow not found" | Subflow not saved before importing main | Save subflow first, then import main with correct name |
| "Confidence is 0" | LLM parsing error | Check LLM response format; retry with different message |

### Debugging Steps

1. **Check Execution History:**
   - In n8n workflow, click **Executions** tab
   - Find failed execution
   - Click to see error details and node output
   - Check which node failed

2. **Test Individual Nodes:**
   - Click node → **Test**
   - Feed sample data
   - See output or error

3. **Check API Quotas:**
   - Gmail: https://console.cloud.google.com/iam-admin/quotas
   - Groq: https://console.groq.com (check usage)
   - Discord: Check webhook history in server settings

4. **Validate Credentials:**
   - Click **Credentials** → Test each connection
   - Green checkmark = working
   - Red X = fix auth

### Test Data Examples

**High Intent Lead:**
```json
{
  "name": "Michael Chen",
  "email": "mchen@globaltech.com",
  "company": "GlobalTech Solutions",
  "subject": "Urgent: Sales Automation Solution Needed",
  "message": "Hi, we're a rapidly growing SaaS company with 300 salespeople across 5 regions. Our current system is causing pipeline visibility issues. We need to implement a new solution by end of Q1 2024. We have a budget of $200k and our VP Sales and CTO are ready to evaluate. Can you send over a demo link and pricing?"
}
```
**Expected:** High Intent (90%+), CRM entry created, priority email sent

**Medium Intent Lead:**
```json
{
  "name": "Jennifer Park",
  "email": "jpark@startups.io",
  "company": "StartupXYZ",
  "subject": "Question about your platform",
  "message": "Hi there, I came across your product and it looks interesting. We're a 50-person startup and might need something like this in the future. Do you have any case studies I could review? Also, is there a free trial available?"
}
```
**Expected:** Medium Intent (60-70%), demo email sent

**Low Intent Lead:**
```json
{
  "name": "University Student",
  "email": "student@university.edu",
  "company": "University of XYZ",
  "subject": "Sales automation for thesis research",
  "message": "Hello, I'm writing a thesis on sales automation tools. Could you send me information about your pricing and features? I'm not a paying customer, just doing research."
}
```
**Expected:** Low Intent (20-30%), resources email sent

---

## Monitoring & Maintenance

### Weekly Checks

1. **Review Classification Accuracy:**
   - Check Google Sheets "All Logs"
   - Spot-check a few leads
   - Are categories matching reality?
   - If not, refine system prompt in subflow

2. **Monitor Error Rate:**
   - Check error alerts received
   - If > 5% errors, investigate API issues
   - Contact Groq/Gmail support if needed

3. **Validate Email Delivery:**
   - Check if sales team is receiving Discord alerts
   - Verify email responses going out
   - Test clicking links in emails

4. **Check API Quotas:**
   - Gmail: Should be < 10% of daily quota
   - Groq: Should be < 20% of minute quota
   - If approaching limits, upgrade plan or optimize

### Monthly Maintenance

1. **Refine Prompt:**
   - Analyze misclassified leads
   - Update system message in subflow
   - Re-test with problematic examples

2. **Audit Trail:**
   - Export Google Sheets to backup
   - Review top keywords triggering high intent
   - Adjust industry targeting if needed

3. **Template Updates:**
   - Update email templates with seasonal content
   - Change CTA links if needed
   - Adjust company name/contact info

### Scaling Considerations

**If handling 100+ leads/day:**
1. Switch to Pipedrive/HubSpot instead of Google Sheets
2. Add lead deduplication (check if email exists first)
3. Implement retry logic on API failures
4. Monitor and optimize Groq model selection
5. Consider batch processing for efficiency

**If need custom categorization:**
1. Fine-tune Groq model or switch to larger model
2. Add enrichment step (company lookup, tech stack detection)
3. Implement multi-stage classification (industry → department → intent)

---


## Cost Breakdown

| Component | Cost | Notes |
|-----------|------|-------|
| Groq API | $0 | Free tier, unlimited for this use case |
| Gmail API | $0 | Free tier, 1M quota/day |
| Google Sheets | $0 | Free tier, unlimited |
| Discord | $0 | Free tier, unlimited |
| n8n | $0 (self-hosted) or $0.50/mo (cloud) | Self-host recommended |
| **TOTAL** | **$0** | Fully free workflow |

---

## Support & Questions

- **n8n Docs:** https://docs.n8n.io
- **Groq Console:** https://console.groq.com
- **Gmail API:** https://developers.google.com/gmail/api
- **Discord Webhooks:** https://discord.com/developers/docs/resources/webhook

---

