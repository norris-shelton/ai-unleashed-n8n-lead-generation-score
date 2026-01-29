**allin1.app**

AI & Automation Agency

**n8n Workshop**

Build Your First Automation Live

**INTERACTIVE PARTICIPANT WORKBOOK**

Led by Hayley

*AI Unleashed Intensive — Cancun 2025*

*Everyone builds. Everyone learns. Let's automate together.*

| Your Details |  |
| :---- | :---- |
| **Name:** |  |
| **Date:** |  |

# **Pre-Workshop Checklist**

Make sure you have everything ready before we begin\!

## **Essential (Required)**

☐ Laptop with modern browser (Chrome, Firefox, or Edge)

☐ Stable internet connection

☐ n8n account created (free at n8n.io)

## **For Today's Build**

☐ Google account (for Sheets integration)

☐ Slack workspace access (for notifications)

☐ OpenAI API key OR Anthropic API key

### **How to Get Your API Keys**

* **OpenAI:** platform.openai.com → API Keys → Create new secret key  
* **Anthropic:** console.anthropic.com → API Keys → Create Key

💡 Note: OpenAI charges per API call. Today's workshop will cost approximately $0.01-0.05. We'll use gpt-4o-mini to minimise costs.

## **Your Details (Fill In)**

**n8n Account Email:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Google Account:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Slack Workspace:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**OpenAI/Anthropic Key (first 8 chars only):** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# **What is n8n?**

n8n (pronounced 'n-eight-n') is a **visual workflow automation tool** that connects your apps and services without writing code.

### **The Simple Explanation**

Think of n8n like a digital conveyor belt:

**Data IN  →  Gets PROCESSED  →  Goes OUT**

### **Key Features**

* **Visual & No-Code:** Drag-and-drop interface, no programming needed  
* **Open Source:** Free to use, self-host option available  
* **400+ Integrations:** Google, Slack, Notion, OpenAI, and hundreds more  
* **AI-Ready:** Built-in nodes for ChatGPT, Claude, and other AI tools

### **My Notes**

# **BUILD STEP 1: n8n Form Trigger**

n8n creates and hosts a form for you — no external tools needed\!

## **Follow These Steps**

1. **Click \+** on the canvas (or press Tab) to open the node panel  
2. **Search for "n8n Form Trigger"** and select it  
3. **Set Form Title:** 'Contact Us' (or your preferred name)  
4. **Add Field 1:** Name (Text) — Mark as Required  
5. **Add Field 2:** Email (Email) — Mark as Required  
6. **Add Field 3:** Company (Text) — Leave as Optional  
7. **Add Field 4:** Message (Textarea) — Mark as Required  
8. **Click "Test step"** to preview and test your form

**Write Down Your Form URL:**

✅ CHECKPOINT: You should see a Form Trigger node with 4 fields and a preview URL\!

# **BUILD STEP 2: AI Lead Analysis**

Now we'll add AI to analyse and score incoming leads automatically.

## **Follow These Steps**

9. **Click \+ after the Form Trigger node** (or drag from the dot)  
10. **Search for "OpenAI"** and select 'OpenAI Chat Model'  
11. **Click 'Create new credential'** and paste your API key  
12. **Set Model to:** gpt-4o-mini (fast and cheap\!)  
13. **Copy the prompt** from the box below into the Messages field  
14. **Enable 'Output as JSON'** option

**📋 COPY THIS PROMPT:**

Analyse this lead submission and provide:1. Lead Score: A number from 1-10 (10 \= highest quality)2. Key Interests: What they're interested in3. Suggested Action: What the sales team should doRespond in JSON format:{"score": \<number\>, "interests": "...", "suggested\_action": "...", "summary": "..."}LEAD DATA:Name: {{ $json.Name }}Email: {{ $json.Email }}Company: {{ $json.Company }}Message: {{ $json.Message }}

⚠️ IMPORTANT: Use {{ $json.Name }}, {{ $json.Email }}, etc. — NOT {{ $json.body }}. Form Trigger outputs field names directly\!

✅ CHECKPOINT: Two nodes connected: Form Trigger → AI Analysis

# **BUILD STEP 3: Save to Google Sheets**

## **FIRST: Create Your Google Sheet**

15. Open Google Sheets and create a new blank spreadsheet  
16. Name it "Lead Tracker" (or your preferred name)  
17. Add these column headers in Row 1:

| A: Timestamp | B: Name | C: Email | D: Company | E: Message | F: AI\_Score | G: AI\_Summary |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |

## **THEN: Add the Google Sheets Node**

18. **Click \+** after the AI node  
19. **Search for "Google Sheets"** and select it  
20. **Set Operation to "Append Row"**  
21. **Click 'Create credential'** and sign in with Google  
22. Select your spreadsheet and sheet  
23. Use "Map automatically" or manually map columns

**Your Google Sheet URL:**

✅ CHECKPOINT: Three nodes connected: Form → AI → Sheets

# **BUILD STEP 4: Slack Notification**

Finally, let's notify your team when a new lead comes in.

## **Follow These Steps**

24. **Click \+** after the Google Sheets node  
25. **Search for "Slack"** and select it  
26. **Set Operation to "Send Message"**  
27. **Click 'Create credential'** and connect your Slack workspace  
28. Select your channel (e.g., \#leads or \#general)  
29. Copy the message template from below

**📋 COPY THIS SLACK MESSAGE:**

🔔 \*New Lead Alert\!\*👤 \*Name:\* {{ $('Lead Form').item.json.Name }}📧 \*Email:\* {{ $('Lead Form').item.json.Email }}🏢 \*Company:\* {{ $('Lead Form').item.json.Company }}💬 \*Message:\*{{ $('Lead Form').item.json.Message }}---🤖 \*AI Analysis\*📊 Score: \*{{ $('AI Lead Analysis').item.json.message.content.score }}/10\*📝 {{ $('AI Lead Analysis').item.json.message.content.summary }}✅ Action: {{ $('AI Lead Analysis').item.json.message.content.suggested\_action }}

💡 PRO TIP: Using $('Node Name') is more reliable than $json — it won't break if you add nodes in between\!

**Your Slack Channel:**

**🎉 WORKFLOW COMPLETE\!**

**Form Trigger → AI Analysis → Google Sheets → Slack**

# **Testing Your Workflow**

## **How to Test**

30. Click "Test workflow" button (top right of screen)  
31. Click "Test step" on the Form Trigger node  
32. Click the Form URL that appears (opens in new tab)  
33. Fill in the form with test data and submit  
34. Watch n8n process each step (green \= success\!)  
35. Check your Google Sheet for the new row  
36. Check Slack for the notification

## **Common Issues & Fixes**

| Problem | Solution |
| :---- | :---- |
| Red node (error) | Click the node to see the error message |
| Auth failed | Re-connect your credential (Google/Slack/OpenAI) |
| No data flowing | Check your {{ expressions }} match field names exactly |
| Sheet not updating | Re-select your spreadsheet in the node |
| Slack not posting | Make sure you selected the right channel |

## **Going Live Checklist**

☐ Test worked successfully with no errors

☐ Toggle 'Activate' switch ON (top right)

☐ Workflow saved (Ctrl/Cmd \+ S)

☐ Using Production URL (not Test URL)

# **Quick Reference Cheat Sheet**

## **Common Expressions**

| Expression | What it does |
| :---- | :---- |
| {{ $json }} | All data from previous node |
| {{ $json.fieldName }} | Specific field from previous node |
| {{ $('Node Name').item.json }} | Data from a specific named node |
| {{ $now }} | Current date/time |
| {{ $json.field || 'default' }} | Field with fallback if empty |

## **Keyboard Shortcuts**

| Shortcut | Action |
| :---- | :---- |
| **Tab** | Open node search |
| **Ctrl/Cmd \+ S** | Save workflow |
| **Ctrl/Cmd \+ Z** | Undo |
| **Delete** | Delete selected node |

## **Import the Complete Workflow**

*Stuck? Import the pre-built workflow:*

37. **Download:** n8n\_Workshop\_Workflow.json  
38. **In n8n:** Click ⋮ menu → Import from file → Select the JSON

# **Transfer Your Skills: What Else Can You Automate?**

The workflow pattern you learned today — **Trigger → AI Process → Store → Notify** — applies to countless business scenarios. Here's how to adapt it:

## **🎫 Customer Support Tickets**

| Today's Step | Support Version |
| :---- | :---- |
| Form Trigger | Email Trigger (when support@ receives email) |
| AI Lead Analysis | AI Ticket Triage (categorise, detect urgency, suggest response) |
| Save to Sheets | Create ticket in Zendesk/Freshdesk/Notion |
| Slack Alert | Alert support team with priority level |

**Time saved:** 5-10 minutes per ticket × 50 tickets/day \= 4-8 hours/day

## **📧 Email Processing & Triage**

| Today's Step | Email Version |
| :---- | :---- |
| Form Trigger | Gmail/Outlook Trigger (new email received) |
| AI Lead Analysis | AI Email Classifier (spam, urgent, action needed, FYI) |
| Save to Sheets | Add labels in Gmail / Move to folders |
| Slack Alert | Alert for urgent emails only |

**Time saved:** 30 minutes/day on email triage

## **📱 Social Media Monitoring**

| Today's Step | Social Version |
| :---- | :---- |
| Form Trigger | RSS/Twitter/Mention Trigger |
| AI Lead Analysis | AI Sentiment Analysis (positive, negative, neutral) |
| Save to Sheets | Log mentions with sentiment scores |
| Slack Alert | Alert for negative mentions requiring response |

**Time saved:** 1-2 hours/day monitoring social channels

# **More Automation Ideas**

## **📝 Content Creation Pipeline**

* Trigger: Google Form with content brief  
* AI: Generate draft, suggest headlines, create social posts  
* Store: Save to Notion/Google Docs for review  
* Notify: Alert content team for approval

## **💰 Invoice Processing**

* Trigger: Email with PDF attachment  
* AI: Extract vendor, amount, due date, line items  
* Store: Add to accounting software (Xero, QuickBooks)  
* Notify: Alert finance for invoices over £1000

## **🎙️ Meeting Notes Automation**

* Trigger: Recording uploaded to Google Drive  
* AI: Transcribe, extract action items, summarise decisions  
* Store: Create meeting notes doc, log tasks in project tool  
* Notify: Send summary and actions to attendees

## **📊 Automated Weekly Reports**

* Trigger: Schedule (every Friday at 4pm)  
* AI: Pull data from multiple sources, generate insights  
* Store: Create formatted report in Google Docs  
* Notify: Email report to leadership team

## **🧠 Your Automation Ideas**

What repetitive tasks could you automate? Write your ideas here:

1\. 

2\. 

3\. 

# **Notes**

**You Did It\! 🎉**

You've built your first n8n automation\!

*The best automation is the one you actually build and use.*

Start small, iterate, and watch your productivity soar.

## **Resources**

**n8n.io** — Main website  
**docs.n8n.io** — Documentation  
**n8n.io/workflows** — Template library  
**community.n8n.io** — Community forum

**allin1.app**

AI & Automation Agency

Questions? Reach out to Hayley\!

📧 \[YOUR EMAIL\]

💼 \[YOUR LINKEDIN\]

📱 \[QR CODE PLACEHOLDER\]