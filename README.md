# AI Institute Management System

A complete AI-powered Institute Management System built with n8n automation platform. This system automates student enquiries, registration, attendance tracking, fee management, and weekly progress reporting.

## 🚀 Quick Start

### Prerequisites
- Node.js v18+ OR Docker Desktop
- Google Cloud account
- OpenAI API key (or other LLM provider)

### Fastest Setup (Docker)

1. **Start Docker Desktop**
2. **Run n8n:**
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
   ```
3. **Access n8n:** http://localhost:5678
4. **Follow the setup guide below**

### Alternative: n8n Cloud
1. Sign up at https://n8n.io/cloud
2. Import workflows from `workflows/` directory
3. Configure credentials
4. Start using

## 📁 Project Structure

```
.
├── workflows/                    # n8n workflow JSON files
│   ├── 01_AI_Student_Enquiry_Support.json
│   ├── 02_Student_Registration.json
│   ├── 03_Student_Attendance_Tracking.json
│   ├── 04_Student_Fees_And_Payments.json
│   ├── 05_AI_Weekly_Progress_Report.json
│   └── Error_Handler.json
├── data/                         # Sample data for testing
│   ├── sample_students.csv
│   ├── sample_enquiries.csv
│   ├── sample_knowledge_base.csv
│   ├── sample_attendance.csv
│   ├── sample_fees.csv
│   ├── sample_payments.csv
│   └── sample_weekly_progress.csv
├── docs/                         # Documentation
│   ├── GOOGLE_SHEETS_SETUP.md
│   ├── PROJECT_DOCUMENTATION.md
│   └── DEPLOYMENT_GUIDE.md
├── n8n-project/                 # Local n8n installation (if used)
└── README.md
```

## 🎯 Features

### 1. AI Student Enquiry Support
- AI-powered enquiry classification
- Knowledge base lookup
- Automated email responses
- Human review routing

### 2. Student Registration
- Unique student ID generation
- Duplicate email prevention
- Automatic fee record creation
- Registration confirmation emails

### 3. Attendance Tracking
- Trainer-only access
- Student and batch validation
- Duplicate prevention
- Present/Absent tracking

### 4. Fees and Payment Management
- Secure payment recording
- Automatic fee calculation
- Transaction reference validation
- Payment history tracking

### 5. AI Weekly Progress Report
- Scheduled weekly execution
- AI-generated reports
- Google Docs creation
- Email delivery

### 6. Error Handling
- Centralized error logging
- Critical error notifications
- Error status tracking

## 📋 Setup Instructions

### Step 1: Set Up Google Sheets

1. Create a new Google Sheet named `AI_Institute_Management`
2. Create 7 tabs with exact column names (see `docs/GOOGLE_SHEETS_SETUP.md`)
3. Import sample data from `data/` directory
4. Note the spreadsheet ID from URL

### Step 2: Configure Google Cloud Credentials

1. Create Google Cloud project
2. Enable APIs: Google Sheets, Gmail, Google Docs
3. Create OAuth2 credentials
4. Configure in n8n (see `docs/DEPLOYMENT_GUIDE.md`)

### Step 3: Configure LLM Provider

1. Get OpenAI API key (or alternative)
2. Add as credential in n8n
3. Test with a simple LLM node

### Step 4: Import Workflows

1. Open n8n interface
2. Click "Import from File"
3. Import all 6 workflow JSON files
4. Update spreadsheet ID in all Google Sheets nodes
5. Update email addresses in Gmail nodes

### Step 5: Test Workflows

1. Test each workflow with sample data
2. Verify all integrations work
3. Check email delivery
4. Review error handling

### Step 6: Activate

1. Activate workflows after testing
2. Monitor first few executions
3. Configure error notifications

## 📚 Documentation

- **[Google Sheets Setup](docs/GOOGLE_SHEETS_SETUP.md)** - Detailed database setup
- **[Project Documentation](docs/PROJECT_DOCUMENTATION.md)** - Complete system documentation
- **[Deployment Guide](docs/DEPLOYMENT_GUIDE.md)** - Deployment options and configuration

## 🔐 Security Features

- **Data Privacy:** Fictional data for testing, restricted access
- **Human Oversight:** Complaints and sensitive issues routed to staff
- **Financial Security:** Authorised staff only, deterministic calculations
- **Access Control:** Role-based form access
- **Auditability:** Timestamps, execution tracking, error logging

## 🧪 Testing

Sample data is provided in the `data/` directory for testing all workflows:

```bash
# Import these CSV files into your Google Sheets tabs
data/sample_students.csv → Students tab
data/sample_enquiries.csv → Enquiries tab
data/sample_knowledge_base.csv → Knowledge_Base tab
data/sample_attendance.csv → Attendance tab
data/sample_fees.csv → Fees tab
data/sample_payments.csv → Payments tab
data/sample_weekly_progress.csv → Weekly_Progress tab
```

## 🚦 Workflow Status

| Workflow | Status | Description |
|----------|--------|-------------|
| 01_AI_Student_Enquiry_Support | ✅ Ready | AI-powered enquiry system |
| 02_Student_Registration | ✅ Ready | Automated registration |
| 03_Student_Attendance_Tracking | ✅ Ready | Daily attendance marking |
| 04_Student_Fees_And_Payments | ✅ Ready | Payment management |
| 05_AI_Weekly_Progress_Report | ✅ Ready | Weekly reporting |
| Error_Handler | ✅ Ready | Centralized error handling |

## 🛠️ Troubleshooting

### Docker won't start
```bash
# Check if Docker Desktop is running
docker --version

# Start Docker Desktop from Windows Start menu
```

### n8n won't connect to Google Sheets
- Verify spreadsheet ID is correct
- Check OAuth2 credentials
- Ensure proper sharing permissions

### Workflows not triggering
- Check workflow is active
- Verify form is published
- Review credentials configuration

### Emails not sending
- Verify Gmail credentials
- Check email address format
- Review Gmail API quotas

## 📞 Support

- n8n Documentation: https://docs.n8n.io
- n8n Community: https://community.n8n.io
- Project Issues: Check documentation first

## 📝 License

This project is for educational purposes. Ensure compliance with data protection regulations when using real student data.

## 🎓 Learning Resources

- n8n Tutorials: https://n8n.io/learn
- Google Sheets API: https://developers.google.com/sheets/api
- OpenAI API: https://platform.openai.com/docs

## 🔄 Updates

To update workflows:
1. Export current workflows
2. Make changes
3. Test thoroughly
4. Replace in production
5. Monitor for issues

## 🤝 Contributing

This is a complete project ready for deployment. For customizations:
1. Review existing workflow structure
2. Make incremental changes
3. Test each change
4. Document modifications

## 📈 Next Steps

After deployment:
1. Train staff on using forms
2. Set up monitoring
3. Configure backup schedule
4. Document customizations
5. Plan for regular updates

---

**Built with ❤️ using n8n**
