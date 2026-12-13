# 🚀 AI Marketing Automation using n8n & Google Gemini

An AI-powered marketing automation workflow built using **n8n, Google Gemini AI, Google Sheets, and Gmail**.

This project automatically generates marketing campaigns, Instagram captions, headlines, hashtags, and advertising copy using AI. It also saves campaign data to Google Sheets and sends marketing reports through Gmail.

## 🎯 Project Overview

The goal of this project is to simplify marketing activities using AI and no-code automation.

Businesses can generate marketing content automatically without manually creating every campaign.

## ✨ Key Features

- 🤖 AI-powered Marketing Campaign Generation
- ✍️ Instagram Caption Generation
- 📝 Marketing Headline Generation
- #️⃣ Hashtag Generation
- 📢 Advertising Copy Generation
- 📊 Automatic Google Sheets Data Storage
- 📧 Gmail Marketing Report Notifications

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Google Gemini AI | AI Content Generation |
| Google Sheets | Campaign Data Storage |
| Gmail | Email Notifications |
| JavaScript | Output Formatting |
| Prompt Engineering | AI Instructions |

## ⚙️ Workflow Architecture

```text
Manual Trigger
      |
      v
Campaign Details
      |
      v
Google Gemini AI
      |
      v
Format Marketing Output
      |
      v
Google Sheets
      |
      v
Gmail Notification
```

## 🔄 How It Works

1. **Manual Trigger:** Starts the automation workflow.
2. **Campaign Details:** Provides business name, target audience, marketing goals, and services.
3. **Google Gemini AI:** Generates marketing campaign content.
4. **Format Marketing Output:** Formats the AI-generated response.
5. **Google Sheets:** Stores campaign content, generated date, and status.
6. **Gmail:** Sends the marketing campaign report through email.

## 📋 Generated Marketing Content

The workflow generates:

- Campaign Ideas
- Marketing Headlines
- Instagram Captions
- Call To Action (CTA)
- 5 Hashtags
- 3 Advertising Copy Variations

## 🚀 Installation & Setup

### Step 1: Download the Workflow

Download the n8n JSON workflow file from this repository.

### Step 2: Import into n8n

1. Open your n8n account.
2. Click the three-dot menu.
3. Select Import from File.
4. Upload the workflow JSON file.

### Step 3: Configure Google Gemini

1. Get your Gemini API key.
2. Open the HTTP Request node.
3. Add your API key securely.
4. Verify the API request configuration.

### Step 4: Connect Google Sheets

1. Create a Google Spreadsheet.
2. Add columns:
   - campaign
   - generated_at
   - status
3. Connect your Google account.
4. Configure Append Row.

### Step 5: Connect Gmail

1. Configure Gmail credentials.
2. Add your recipient email address.
3. Configure the email subject and message.

### Step 6: Execute Workflow

Click Execute Workflow and check the output of each node.



## 💡 Learning Outcomes

Through this project, I learned:

- Building AI automation workflows using n8n.
- Integrating Google Gemini API.
- Connecting Google Sheets with n8n.
- Automating Gmail notifications.
- Creating AI-powered marketing content.
- Understanding practical no-code automation.

## 🔮 Future Improvements

- Social Media Publishing Automation.
- Automated Marketing Analytics.
- Multiple Campaign Generation.
- Lead Generation Integration.
- Marketing Performance Tracking.

## 👨‍💻 Author

**Aditya Rokade**

AI Automation Learner | No-Code Developer | Aspiring AI Founder

Building practical AI automation projects and exploring how AI can help businesses save time and improve productivity.

---

⭐ If you find this project useful, consider giving this repository a star!

#AIAutomation #n8n #GoogleGemini #MarketingAutomation #NoCode
