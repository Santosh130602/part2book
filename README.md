# BookLeaf Publishing — Assignment 2
## Author Royalty Dashboard & Automated Notification System
### Built with Bubble.io + n8n + Groq AI

---

## Live Application

- **Bubble App URL**: `https://bookleaf-18756.bubbleapps.io/version-test`
- **Admin Login**: admin@bookleaf.com / admin123
- **Sample Author Login**: priya.sharma@email.com / author123

---

## What This System Does

This system has two parts working together:

```
Bubble App (Frontend + Database)
        ↕
n8n Workflow (Automation)
        ↕
Groq AI (Email Generation)
```

**Authors** can log in and see their royalty data.
**Admins** can see all authors and trigger AI-generated royalty summary emails.

---

## Technology Stack

| Tool | Purpose | Why I chose it |
|------|---------|----------------|
| Bubble.io | Frontend app + Database | Required by assignment. No-code platform that handles auth, database, and UI |
| n8n Cloud | Workflow automation | Required by assignment. Connects Bubble to AI, handles errors gracefully |
| Groq AI (llama-3.3-70b-versatile) | Email generation | Free tier available, very fast, excellent instruction following |
| Bubble API Connector | Bubble → n8n communication | Built-in Bubble plugin for calling external APIs |

---

## Part A — Bubble Application

### A1. Database Schema

I structured the database into 3 main data types, thinking about it like a relational database:

```
User (built-in Bubble type)
├── email (text)
├── role (text) — "author" or "admin"
└── author_profile (Author) — links user to their author record

Author
├── author_id (text) — e.g. AUTH001
├── name (text)
├── email (text)
├── phone (text)
├── city (text)
└── joined_date (date)

Book
├── title (text)
├── isbn (text)
├── genre (text)
├── publication_date (date)
├── status (text) — "Published & Live" or "In Production - ..."
├── mrp (number)
├── author_royalty_per_copy (number)
├── total_copies_sold (number)
├── total_royalty_earned (number)
├── royalty_paid (number)
├── royalty_pending (number)
├── last_royalty_payout_date (date)
├── print_partner (text)
├── available_on (text) — comma separated platforms
└── author (Author) — links book to author

NotificationLog
├── author (Author)
├── triggered_at (date)
├── status (text) — "Success" or "Failed"
├── email_content (text) — full AI generated email
└── triggered_by (text) — admin who triggered it
```

### Why I structured it this way:

- **Author and User are separate** — Bubble's User type handles authentication. Author type stores publishing data. They are linked via the `author_profile` field on User. This keeps auth concerns separate from business data.
- **Book has a direct Author link** — Every book has an `author` field pointing to an Author record. This makes it easy to filter books by author in searches.
- **NotificationLog stores full email content** — This way admins can review exactly what was sent to each author, not just the status.
- **available_on as text** — Bubble does not have a native list of text field on the free plan, so platforms are stored as a comma-separated string e.g. "Amazon India, Flipkart, BookLeaf Store". This is readable and sufficient for display purposes.

---

### A2. Author Portal

**Pages built:**
- `index` — Login page
- `author-dashboard` — Author's main view

**Features:**
- Email/password login via Bubble's built-in auth
- Each author sees ONLY their own books (enforced by privacy rules)
- Summary cards showing total books, total earned, total paid, total pending
- Repeating group listing all books with full royalty details
- Traffic light badge per book showing payout status

**Traffic Light Logic:**

| Badge | Color | Condition |
|-------|-------|-----------|
| ✓ Paid | Green | royalty_pending = 0 AND status = Published & Live |
| ⚠ Overdue | Red | royalty_pending > 0 AND last payout > 90 days ago OR never paid for book published 90+ days ago |
| ⏳ Pending | Yellow | royalty_pending > 0 AND within normal payout cycle |
| In Production | Grey | status contains "In Production" |

---

### A3. Admin Portal

**Pages built:**
- `admin-dashboard` — All authors list + notification log
- `author-detail` — Individual author's full data + trigger button

**Features:**
- See all 10 authors with summary stats
- Search by author name
- Filter by city
- Filter by payout status (Fully Paid / Pending / Overdue)
- Click any author → go to detail page
- "Generate & Send Royalty Summary" button per author
- "Send Summary to All Pending Authors" bulk button
- Notification log showing all triggered summaries with status

---

### A4. Privacy Rules

Set up in Bubble's Data → Privacy tab:

**Author type:**
```
Rule 1 — Own data only:
When: Current User's author_profile = This Author
Permissions: Find in searches ✅, View all fields ✅

Rule 2 — Admin access:
When: Current User's role = "admin"
Permissions: Find in searches ✅, View all fields ✅
```

**Book type:**
```
Rule 1 — Author sees own books:
When: Current User's author_profile = This Book's author
Permissions: Find in searches ✅, View all fields ✅

Rule 2 — Admin access:
When: Current User's role = "admin"
Permissions: Find in searches ✅, View all fields ✅
```

**NotificationLog type:**
```
Rule 1 — Admin access:
When: Current User's role = "admin"
Permissions: Find in searches ✅, View all fields ✅

Rule 2 — Author sees own logs:
When: Current User's author_profile = This NotificationLog's author
Permissions: Find in searches ✅, View all fields ✅
```

**Testing privacy:** Logged in as priya.sharma@email.com — can only see her 2 books. Searched for other authors' books — returns empty. Logged in as admin — can see all 10 authors and 18 books.

---

## Part B — n8n Workflow

### Workflow Overview:

```
[Webhook] → [IF: Validate API Key] → [Set Variables] → [HTTP: Groq AI]
                                                              ↓
[Bubble NotificationLog] ← [Set: Extract Response] ← [Success]
        ↑
[Error Handler] ← [Failed] ← if any node fails
```

### Node by Node Explanation:

**Node 1 — Webhook (trigger)**
- Method: POST
- Path: `bookleaf-royalty`
- Listens for calls from Bubble
- Receives author data as JSON body

**Node 2 — IF (API Key Validation)**
- Checks: `headers['x-api-key'] = BL_SECRET_2024`
- True branch → continue processing
- False branch → Stop and Error (unauthorized)
- This prevents anyone without the key from triggering the workflow

**Node 3 — Set Variables**
- Extracts from webhook body:
  - author_id, author_name, author_email, books_data, summary

**Node 4 — HTTP Request (Groq AI)**
- Calls Groq API with the author's full data
- Model: llama-3.3-70b-versatile
- Temperature: 0.3 (consistent, factual responses)
- Max tokens: 800 (enough for a complete email)

**Node 5 — Set (Extract Response)**
- Pulls the generated email from:
  `choices[0].message.content`

**Node 6 — HTTP Request (callback to Bubble)**
- Calls Bubble's backend workflow endpoint
- Sends: author_id, status: "Success", email_content, timestamp

**Node 7 — Error Handler**
- Attached to Node 4 (Groq call)
- If AI fails → calls same Bubble endpoint
- Sends: author_id, status: "Failed", empty email_content
- Ensures notification log always gets updated even on failure

---

### Data sent from Bubble to n8n:

```json
{
  "author_id": "AUTH001",
  "author_name": "Priya Sharma",
  "author_email": "priya.sharma@email.com",
  "books_data": [
    {
      "title": "Whispers of the Ganges",
      "status": "Published & Live",
      "total_copies_sold": 342,
      "total_royalty_earned": 11970,
      "royalty_paid": 8400,
      "royalty_pending": 3570,
      "last_royalty_payout_date": "2025-10-15"
    }
  ],
  "summary": {
    "total_books": 2,
    "total_earned": 19908,
    "total_paid": 16338,
    "total_pending": 3570
  }
}
```

---

### AI Prompt Strategy:

I used a two-part prompt (system + user) to control tone and content:

**System prompt** — sets the persona and rules:
```
You are a support representative at BookLeaf Publishing 
writing royalty summary emails to authors. Be empathetic, 
professional, and specific with numbers. BookLeaf pays 
royalties quarterly within 45 days of quarter end. 
Minimum payout threshold is Rs 1000.
```

**User prompt** — provides the data:
```
Write a royalty summary email for [author_name].
Books data: [books_data]
Include:
- Personalized greeting using author's first name
- Each book's sales and royalty figures
- Total earned / paid / pending summary
- Next payout date explanation
- Books in production status update
- Warm professional closing matching BookLeaf tone
```

**Why this approach:**
- System prompt keeps tone consistent across all authors
- User prompt injects only the relevant data for that specific author
- Temperature 0.3 keeps responses factual and consistent
- Max 800 tokens keeps emails concise and readable

**Edge cases handled by the prompt:**
- Author with no payouts ever → AI explains first payout timing
- Books in production → AI mentions current stage
- All royalties paid → AI gives positive acknowledgment
- Pending below Rs 1000 threshold → AI explains rollover

---

## Part C — Integration & Error Handling

### Webhook Security:

Every call from Bubble to n8n includes a secret header:
```
x-api-key: BL_SECRET_2024
```

n8n's IF node validates this header on every request. If the key is missing or wrong → workflow stops immediately with error. This prevents unauthorized triggers.

### Error Handling in n8n:

| Failure scenario | What happens |
|-----------------|--------------|
| Groq AI is down | Error handler fires → logs "Failed" in Bubble |
| Bubble API unreachable | n8n retries 3 times → logs error in execution log |
| Invalid author_id | Bubble backend workflow returns error → n8n logs it |
| Timeout (>15 seconds) | n8n cancels request → error handler fires |

### Error Handling in Bubble:

- Button shows loading state while waiting for n8n
- If n8n returns error → alert shown to admin: "Failed to generate summary. Please try again."
- Notification log updates immediately with Failed status
- Admin is never left staring at a blank screen

### Idempotency:

Before calling n8n, the button workflow checks:
```
Search for NotificationLogs
where author = Current Page Author
AND triggered_at > Current datetime - 5 minutes
:count = 0
```

If count > 0 → workflow stops → shows message: "Summary already sent recently. Please wait 5 minutes."

This prevents duplicate emails from double-clicking.

---

## Sample AI Generated Email

Here is an example of what Groq generates:

```
Subject: Your BookLeaf Royalty Summary — January 2026

Dear Priya,

I hope this message finds you well. I am writing to share 
your latest royalty summary from BookLeaf Publishing.

WHISPERS OF THE GANGES
Copies Sold: 342
Total Royalty Earned: ₹11,970
Royalty Paid: ₹8,400
Royalty Pending: ₹3,570
Last Payout: 15 October 2025

THE SAFFRON DIARIES
Copies Sold: 189
Total Royalty Earned: ₹7,938
Royalty Paid: ₹7,938
Royalty Pending: ₹0 (Fully paid up!)

OVERALL SUMMARY
Total Earned: ₹19,908
Total Paid: ₹16,338
Total Pending: ₹3,570

Your pending royalty of ₹3,570 for Whispers of the Ganges 
will be processed in the next quarterly payout cycle. 
BookLeaf processes royalties within 45 days of each quarter 
end. Your next expected payout date is 15 February 2026.

Thank you for being a valued BookLeaf author. Your work 
continues to reach readers across India and beyond.

Warm regards,
BookLeaf Publishing Support Team
```

---

## Test Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@bookleaf.com | admin123 |
| Author 1 | priya.sharma@email.com | author123 |
| Author 2 | rohit.kapoor@email.com | author123 |
| Author 3 | ananya.reddy@email.com | author123 |
| Author 4 | vikram.joshi@email.com | author123 |
| Author 5 | meera.nair@email.com | author123 |
| Author 6 | arjun.malhotra@email.com | author123 |
| Author 7 | sneha.kulkarni@email.com | author123 |
| Author 8 | farhan.sheikh@email.com | author123 |
| Author 9 | kavita.deshmukh@email.com | author123 |
| Author 10 | diya.chatterjee@email.com | author123 |

---


## Known Limitations

1. **Email sending** — Currently the AI generated email is stored in NotificationLog but not actually sent via SMTP. Adding an email node in n8n would complete this in production.
2. **Books data as text** — Due to Bubble free plan limitations, available_on is stored as comma-separated text rather than a proper list.
3. **Bulk trigger** — Sends one webhook call per author sequentially. For large author lists this could be slow. In production, n8n's batch processing would handle this better.
4. **Real-time updates** — Notification log refreshes when page loads. A polling mechanism would make it feel more real-time.

---

## Submission Checklist

- [x] Bubble app live URL with test credentials
- [x] n8n workflow exported as JSON
- [x] README documentation
- [x] Screen recording (Loom link below)
- [x] Privacy rules tested and verified
- [x] Error handling tested
- [x] Idempotency tested

**Screen Recording**: [https://drive.google.com/file/d/1vGTv9R3ZAgd22CyAOz_6SqyWIZdhElQd/view?usp=sharing]
**n8n Workflow JSON**: santoshpal1306@gmail.com

---

*BookLeaf Publishing — Technical Assignment 2*
*Full Stack Developer Position*