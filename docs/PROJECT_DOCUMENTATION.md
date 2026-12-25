# AI Institute Management System - Complete Documentation

## Project Overview

This is a complete AI-powered Institute Management System built with n8n automation platform. The system automates student enquiries, registration, attendance tracking, fee management, and weekly progress reporting using Google Sheets as the database.

## System Architecture

```
┌─────────────────┐
│   n8n Workflows │
└────────┬────────┘
         │
         ├─→ Google Sheets (Database)
         ├─→ Gmail (Email Notifications)
         ├─→ Google Docs (Report Generation)
         └─→ LLM Provider (AI Operations)
```

## Modules

### 1. AI Student Enquiry Support
- **Workflow:** `01_AI_Student_Enquiry_Support.json`
- **Purpose:** AI-powered enquiry classification and response system
- **Features:**
  - Form-based enquiry submission
  - AI classification of enquiries into categories
  - Knowledge base lookup for verified answers
  - Automated email responses
  - Human review routing for complex cases

### 2. Student Registration
- **Workflow:** `02_Student_Registration.json`
- **Purpose:** Automated student registration with duplicate prevention
- **Features:**
  - Form-based registration
  - Unique student ID generation
  - Email duplicate detection
  - Automatic fee record initialization
  - Registration confirmation emails

### 3. Attendance Tracking
- **Workflow:** `03_Student_Attendance_Tracking.json`
- **Purpose:** Daily attendance marking by trainers
- **Features:**
  - Trainer-only access form
  - Student and batch validation
  - Duplicate attendance prevention
  - Present/Absent status tracking

### 4. Fees and Payment Management
- **Workflow:** `04_Student_Fees_And_Payments.json`
- **Purpose:** Secure payment recording and fee tracking
- **Features:**
  - Authorised staff-only access
  - Transaction reference validation
  - Automatic fee calculation
  - Payment history tracking
  - Payment acknowledgement emails

### 5. AI Weekly Progress Report
- **Workflow:** `05_AI_Weekly_Progress_Report.json`
- **Purpose:** Automated weekly academic progress reporting
- **Features:**
  - Scheduled weekly execution
  - AI-generated report summaries
  - Google Docs report creation
  - Email delivery to administrators

### 6. Error Handler
- **Workflow:** `Error_Handler.json`
- **Purpose:** Centralized error logging and notification
- **Features:**
  - Error trigger for all workflows
  - Google Sheets error logging
  - Critical error email notifications
  - Error status tracking

## Database Structure

### Google Sheets: AI_Institute_Management

#### Tab 1: Students
| Column | Type | Description |
|--------|------|-------------|
| student_id | Text | Unique student identifier |
| name | Text | Student full name |
| email | Text | Student email address |
| contact | Text | Contact number |
| batch | Text | Assigned batch |
| status | Text | Registration status |
| created_at | Date/Time | Registration timestamp |

#### Tab 2: Enquiries
| Column | Type | Description |
|--------|------|-------------|
| enquiry_id | Text | Unique enquiry identifier |
| student_name | Text | Student name |
| email | Text | Student email |
| message | Text | Enquiry message |
| category | Text | AI-classified category |
| confidence | Number | Classification confidence |
| status | Text | Enquiry status |
| created_at | Date/Time | Enquiry timestamp |

#### Tab 3: Knowledge_Base
| Column | Type | Description |
|--------|------|-------------|
| category | Text | Category of information |
| question | Text | Common question |
| verified_answer | Text | Approved answer |
| source | Text | Information source |
| last_verified | Date | Last verification date |

#### Tab 4: Attendance
| Column | Type | Description |
|--------|------|-------------|
| student_id | Text | Student identifier |
| date | Date | Attendance date |
| batch | Text | Batch name |
| status | Text | Present/Absent |
| marked_by | Text | Trainer email |

#### Tab 5: Fees
| Column | Type | Description |
|--------|------|-------------|
| student_id | Text | Student identifier |
| total_fees | Number | Total course fees |
| paid_amount | Number | Amount paid |
| pending_amount | Number | Amount pending |
| updated_at | Date/Time | Last update timestamp |

#### Tab 6: Payments
| Column | Type | Description |
|--------|------|-------------|
| payment_id | Text | Unique payment identifier |
| student_id | Text | Student identifier |
| amount | Number | Payment amount |
| payment_date | Date | Payment date |
| reference | Text | Transaction reference |
| status | Text | Payment status |

#### Tab 7: Weekly_Progress
| Column | Type | Description |
|--------|------|-------------|
| batch | Text | Batch name |
| week_start | Date | Week start date |
| completed_topics | Text | Topics completed |
| upcoming_topics | Text | Upcoming topics |
| trainer_remarks | Text | Trainer comments |

#### Tab 8: Error_Logs (Optional)
| Column | Type | Description |
|--------|------|-------------|
| error_id | Text | Unique error identifier |
| workflow_name | Text | Workflow name |
| execution_id | Text | Execution ID |
| error_message | Text | Error details |
| timestamp | Date/Time | Error timestamp |
| status | Text | Error status |

## Required Credentials

### 1. Google Sheets OAuth2
- **Purpose:** Read/write access to Google Sheets
- **Setup:**
  1. Create Google Cloud project
  2. Enable Google Sheets API
  3. Create OAuth2 credentials
  4. Add in n8n credentials

### 2. Gmail OAuth2
- **Purpose:** Send email notifications
- **Setup:**
  1. Create Google Cloud project
  2. Enable Gmail API
  3. Create OAuth2 credentials
  4. Add in n8n credentials

### 3. Google Docs OAuth2 (Optional)
- **Purpose:** Create weekly progress reports
- **Setup:**
  1. Create Google Cloud project
  2. Enable Google Docs API
  3. Create OAuth2 credentials
  4. Add in n8n credentials

### 4. OpenAI API (or other LLM)
- **Purpose:** AI classification and response generation
- **Setup:**
  1. Get API key from OpenAI
  2. Add in n8n credentials
  3. Alternative: Use Anthropic, Cohere, or other LLM providers

## Security Features

### Data Privacy
- Fictional data for testing
- No real student data without authorization
- Restricted spreadsheet access

### Human Oversight
- Complaints routed to staff
- Low-confidence AI responses reviewed
- Payment verification required

### Financial Security
- Only authorised staff can record payments
- Transaction reference validation
- Duplicate prevention
- Deterministic calculations (no AI for amounts)

### Access Control
- Trainer-only attendance forms
- Staff-only payment forms
- Restricted credential access

### Auditability
- Timestamps on all records
- Execution status tracking
- Error logging
- Payment history

## Installation Steps

### Option 1: Docker (Recommended)
1. Start Docker Desktop
2. Run: `docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n`
3. Access n8n at http://localhost:5678

### Option 2: n8n Cloud
1. Sign up at https://n8n.io/cloud
2. Import workflows
3. Configure credentials

### Option 3: Local Installation
1. Install Node.js (v18+)
2. Run: `npm install -g n8n`
3. Run: `n8n start`
4. Access n8n at http://localhost:5678

## Workflow Import Instructions

1. Open n8n interface
2. Click "Import from File"
3. Select workflow JSON file
4. Update spreadsheet ID in all Google Sheets nodes
5. Configure credentials
6. Test with sample data
7. Activate when ready

## Testing Instructions

### Workflow 1: AI Student Enquiry Support
1. Submit enquiry form with valid data
2. Verify AI classification
3. Check knowledge base lookup
4. Verify email response
5. Test missing fields
6. Test complaint routing

### Workflow 2: Student Registration
1. Submit registration form
2. Verify student ID generation
3. Check duplicate email prevention
4. Verify fee record creation
5. Confirm email sent

### Workflow 3: Attendance Tracking
1. Submit attendance form
2. Verify student validation
3. Check batch matching
4. Test duplicate prevention
5. Verify status values

### Workflow 4: Fees and Payment Management
1. Submit payment form
2. Verify fee calculation
3. Check transaction reference validation
4. Verify payment history
5. Confirm email sent

### Workflow 5: AI Weekly Progress Report
1. Add weekly progress data
2. Manually trigger workflow
3. Verify report generation
4. Check Google Docs creation
5. Verify email delivery

## Sample Data

Sample data files are provided in the `data/` directory:
- `sample_students.csv`
- `sample_enquiries.csv`
- `sample_knowledge_base.csv`
- `sample_attendance.csv`
- `sample_fees.csv`
- `sample_payments.csv`
- `sample_weekly_progress.csv`

Import these into your Google Sheets tabs for testing.

## Troubleshooting

### Common Issues

**Workflow not triggering:**
- Check workflow is active
- Verify form is published
- Check credentials are configured

**Google Sheets connection error:**
- Verify spreadsheet ID is correct
- Check OAuth2 credentials
- Ensure proper permissions

**Email not sending:**
- Verify Gmail credentials
- Check email address format
- Review Gmail API quotas

**AI classification not working:**
- Verify LLM API key
- Check prompt configuration
- Review token usage

**Duplicate records:**
- Check lookup configuration
- Verify unique constraints
- Review validation logic

## Maintenance

### Regular Tasks
- Monitor error logs
- Review pending enquiries
- Verify payment accuracy
- Update knowledge base
- Check credential expiry

### Backup
- Enable Google Sheets version history
- Export workflow JSONs regularly
- Backup credential configurations

### Updates
- Update n8n regularly
- Review node updates
- Test workflow changes
- Update documentation

## Support

For issues or questions:
1. Check this documentation
2. Review n8n community forums
3. Check Google API documentation
4. Contact n8n support

## License

This project is for educational purposes. Ensure compliance with data protection regulations when using real student data.

## Version History

- v1.0 (2024-12-14): Initial release with 5 core workflows + error handler
