# 📧 Gmail Lead Auto-Reply Automation

An automated workflow built using **n8n** that captures incoming Gmail leads into Google Sheets and instantly sends personalized auto-reply emails to senders.

---

## 🚀 What It Does

- **Monitors** your Gmail inbox every minute for new emails
- **Filters** out emails sent by yourself to prevent loops
- **Saves** lead details (name, email, subject, message) into Google Sheets automatically
- **Sends** an instant auto-reply email back to the sender

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| n8n | Workflow automation platform |
| Gmail API | Trigger on new emails & send replies |
| Google Sheets API | Store lead data |
| OAuth2 | Secure authentication |

---

## 🔁 Workflow Structure

```
[Gmail Trigger - Every 1 min]
           ↓
[IF: Email not from yourself]
           ↓ TRUE
[Google Sheets - Append Row]
           ↓
[Gmail - Send Auto-Reply]
```

---

## 📊 Data Captured in Google Sheets

| Column | Description |
|---|---|
| Name | Sender's name |
| Email | Sender's email address |
| Subject | Email subject line |
| Date | Date email was received |
| Message | Email body/snippet |
| Status | Set as "New Lead" |

---

## ⚙️ How to Set Up

### Prerequisites
- n8n account (cloud or local)
- Google account with Gmail and Google Sheets access

### Steps

1. **Import the workflow**
   - Open n8n
   - Click `+` → `Import from file`
   - Select the `gmail-lead-automation.json` file

2. **Connect Google credentials**
   - Open the Gmail Trigger node
   - Click `Credential` → `Create new`
   - Sign in with your Google account
   - Allow Gmail and Google Sheets permissions

3. **Set up Google Sheet**
   - Create a new Google Sheet named `Gmail Leads`
   - Add these headers in Row 1:
     ```
     Name | Email | Subject | Date | Message | Status
     ```

4. **Configure the IF node**
   - Open the IF node
   - Set `Value 2` to your own Gmail address
   - This prevents the workflow from replying to your own emails

5. **Activate the workflow**
   - Click `Publish` or toggle the switch to ON
   - Workflow is now live!

---

## 🧪 Testing

1. Send a test email to your Gmail from a different account
2. Wait up to 1 minute
3. Verify:
   - ✅ New row appears in Google Sheets
   - ✅ Sender receives an auto-reply email

---

## 📁 Project Files

```
├── gmail-lead-automation.json   # n8n workflow file
├── README.md                    # Project documentation
└── screenshot.png               # Workflow canvas screenshot
```

---

## 💡 Use Cases

- Freelancers managing client inquiries
- Small businesses automating lead capture
- Job seekers automating networking emails
- Anyone wanting instant email responses

---

## 🔮 Future Improvements

- Add Slack notification when a new lead arrives
- Send lead data to a CRM like HubSpot or Notion
- Categorize leads by keywords in the email
- Add follow-up email after 24 hours

---

## 👨‍💻 Author

**Aswath Satish**
- GitHub: [github.com/aswathsatish](https://github.com/aswathsatish)

---

## 📄 License

MIT License — feel free to use and modify this workflow!
