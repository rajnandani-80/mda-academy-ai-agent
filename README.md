# 🤖 MDA Academy – AI-Powered WhatsApp Assistant

An intelligent WhatsApp automation system built using **n8n, WAPIO, AI Agents, Google Sheets, and Google Drive** to automate student enquiries and simplify lead management for Manish Digital Academy.

## 📌 About the Project

MDA Academy AI Assistant is designed to automate communication between an academy and prospective students.

The AI Agent receives student enquiries through WhatsApp, understands their questions, provides relevant course information, identifies interested students, and maintains conversation records in Google Sheets.

It also supports course poster retrieval from Google Drive and automated sharing through WhatsApp.

The main objective is to reduce repetitive manual communication and make student enquiry management more efficient.

## ✨ Key Features

### 1. WhatsApp Message Automation
- Receives incoming WhatsApp messages.
- Processes messages through an n8n workflow.
- Generates AI-powered responses.
- Automatically sends replies through WhatsApp.

### 2. AI-Powered Course Enquiries

The assistant provides information about different courses offered by MDA Academy:

- Digital Marketing
- Meta Ads
- Web Development
- AI & Web Development
- Freelancing

### 3. Student Lead Identification
- Identifies students interested in courses.
- Extracts available lead information.
- Organizes student enquiry details.
- Stores interested student information in Google Sheets.

### 4. Course Poster Automation
- Searches course posters stored in Google Drive.
- Finds relevant course information and poster links.
- Uses JavaScript to extract the required image URL.
- Sends the relevant course poster through WhatsApp.

### 5. Unknown Query Management
- Identifies queries that cannot be answered using available information.
- Separates unknown queries for review.
- Helps identify missing course information.

### 6. Google Sheets Integration

The workflow maintains four sheets:

| Sheet | Purpose |
|---|---|
| Conversation History | Stores messages, timestamps, sender numbers and bot replies |
| Unknown Data | Records unanswered or unknown queries |
| Conversation Summary | Organizes conversation summary information |
| Interested Student | Maintains interested student and follow-up details |

## ⚙️ Workflow Architecture

```text
             Student
                |
                v
          WhatsApp Message
                |
                v
           WAPIO Trigger
                |
                v
             n8n Cloud
                |
                v
             AI Agent
                |
        +-------+-------+
        |       |       |
        v       v       v
      Reply   Lead    Course
      Logic   Data    Poster
        |       |       |
        v       v       v
     WhatsApp Google  Google Drive
      Reply   Sheets    Search
                         |
                         v
                    JavaScript
                   URL Extraction
                         |
                         v
                    WhatsApp
                   Image Reply

         Unknown Queries
                |
                v
           Google Sheets
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow automation |
| WAPIO | WhatsApp integration |
| AI Agent | Natural language understanding and response generation |
| Google Sheets | Conversation and lead management |
| Google Drive | Course poster storage |
| JavaScript | Data extraction and processing |
| APIs and Webhooks | Communication between services |

## 🔄 How It Works

1. A student sends a message to the academy's WhatsApp number.
2. WAPIO receives the incoming message.
3. The n8n workflow processes the message.
4. The AI Agent understands the enquiry and generates an appropriate response.
5. The workflow handles the relevant response path, such as:
   - General course enquiries.
   - Interested student identification.
   - Course poster requests.
   - Unknown queries.
6. The generated response or course poster is sent through WhatsApp.
7. Conversation and lead information is stored in Google Sheets.


## 🚀 Setup Instructions

### Prerequisites

- n8n Cloud account
- WAPIO account and API credentials
- Google account
- Google Sheets and Google Drive access
- AI model API credentials

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/rajnandani-80/mda-academy-ai-agent.git
```

**2. Navigate to the project**

```bash
cd mda-academy-ai-agent
```

**3. Import the workflow**

- Open your n8n Cloud workspace.
- Import the exported workflow JSON.
- Configure the required credentials.

**4. Connect integrations**

Configure WAPIO, AI model, Google Sheets and Google Drive credentials in n8n.

**5. Test the workflow**

Send sample WhatsApp enquiries and verify AI responses, poster delivery and Google Sheets records.

**6. Activate the workflow**

Activate the workflow after successful testing.

## 🔐 Security

- API keys and credentials are stored securely in n8n.
- Sensitive information should not be uploaded to GitHub.
- Student phone numbers and personal details should remain private.
- Workflow exports must be sanitized before public sharing.

## 🔮 Future Improvements

- Automated follow-up reminders.
- Advanced lead qualification.
- Student enquiry analytics dashboard.
- CRM integration.
- Improved multilingual support.
- Admin notifications for important enquiries.

## 👩‍💻 Author

**Rajnandani Singh**

B.Tech – Computer Science & Engineering  
Specialization: Full Stack Web Development

- GitHub: [rajnandani-80](https://github.com/rajnandani-80)
- LinkedIn: [Rajnandani Singh](https://www.linkedin.com/in/rajnandanisingh80/)

---

**Built with ❤️ using n8n, AI Agents, WhatsApp Automation, and Google Workspace.**
