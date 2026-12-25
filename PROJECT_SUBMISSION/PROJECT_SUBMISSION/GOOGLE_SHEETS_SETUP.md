# Google Sheets Setup Guide for AI Institute Management System

## Overview
This guide explains how to set up the Google Sheets database for the AI Institute Management System.

## Create the Spreadsheet

1. Go to [sheets.google.com](https://sheets.google.com)
2. Click "Blank" to create a new spreadsheet
3. Name the spreadsheet: `AI_Institute_Management`

## Create the 7 Required Tabs

### Tab 1: Students
**Purpose:** Store all student registration information

**Columns (in this exact order):**
- student_id (Text)
- name (Text)
- email (Text)
- contact (Text)
- batch (Text)
- status (Text)
- created_at (Date/Time)

**Sample Data:**
| student_id | name | email | contact | batch | status | created_at |
|------------|------|-------|---------|-------|--------|------------|
| STU-20241214-001 | John Doe | john.doe@example.com | +1234567890 | Batch-A | Pending Verification | 2024-12-14 |
| STU-20241214-002 | Jane Smith | jane.smith@example.com | +0987654321 | Batch-B | Active | 2024-12-14 |

---

### Tab 2: Enquiries
**Purpose:** Store student questions and AI classification results

**Columns (in this exact order):**
- enquiry_id (Text)
- student_name (Text)
- email (Text)
- message (Text)
- category (Text)
- confidence (Number)
- status (Text)
- created_at (Date/Time)

**Sample Data:**
| enquiry_id | student_name | email | message | category | confidence | status | created_at |
|------------|--------------|-------|---------|----------|------------|--------|------------|
| ENQ-001 | Alice Brown | alice@example.com | What are the course fees? | Fees | 0.95 | Responded | 2024-12-14 |
| ENQ-002 | Bob Wilson | bob@example.com | When does the next batch start? | Course | 0.88 | Pending | 2024-12-14 |

---

### Tab 3: Knowledge_Base
**Purpose:** Store approved institute information used by the AI assistant

**Columns (in this exact order):**
- category (Text)
- question (Text)
- verified_answer (Text)
- source (Text)
- last_verified (Date)

**Sample Data:**
| category | question | verified_answer | source | last_verified |
|----------|----------|-----------------|--------|---------------|
| Course | What courses do you offer? | We offer Data Science, Machine Learning, and AI courses. | Admin | 2024-12-01 |
| Fees | What is the fee structure? | Contact the administration team for current fee details. | Admin | 2024-12-01 |
| Admission | How do I register? | Submit the registration form on our website. | Admin | 2024-12-01 |

**IMPORTANT:** Never create fake institute policies, course fees, schedules or admission details. If verified information is unavailable, leave the relevant information blank and route the enquiry to an authorised staff member.

---

### Tab 4: Attendance
**Purpose:** Maintain daily attendance records

**Columns (in this exact order):**
- student_id (Text)
- date (Date)
- batch (Text)
- status (Text)
- marked_by (Text)

**Sample Data:**
| student_id | date | batch | status | marked_by |
|------------|------|-------|--------|-----------|
| STU-20241214-001 | 2024-12-14 | Batch-A | Present | trainer@institute.com |
| STU-20241214-002 | 2024-12-14 | Batch-B | Absent | trainer@institute.com |

**Allowed Status Values:**
- Present
- Absent

---

### Tab 5: Fees
**Purpose:** Maintain each student's fee summary

**Columns (in this exact order):**
- student_id (Text)
- total_fees (Number)
- paid_amount (Number)
- pending_amount (Number)
- updated_at (Date/Time)

**Sample Data:**
| student_id | total_fees | paid_amount | pending_amount | updated_at |
|------------|------------|-------------|----------------|------------|
| STU-20241214-001 | 30000 | 20000 | 10000 | 2024-12-14 |
| STU-20241214-002 | 30000 | 0 | 30000 | 2024-12-14 |

---

### Tab 6: Payments
**Purpose:** Maintain a separate historical record of every payment

**Columns (in this exact order):**
- payment_id (Text)
- student_id (Text)
- amount (Number)
- payment_date (Date)
- reference (Text)
- status (Text)

**Sample Data:**
| payment_id | student_id | amount | payment_date | reference | status |
|------------|------------|--------|--------------|-----------|--------|
| PAY-001 | STU-20241214-001 | 20000 | 2024-12-14 | TXN123456 | Verified |
| PAY-002 | STU-20241214-001 | 10000 | 2024-12-15 | TXN123457 | Pending |

---

### Tab 7: Weekly_Progress
**Purpose:** Maintain weekly academic progress

**Columns (in this exact order):**
- batch (Text)
- week_start (Date)
- completed_topics (Text)
- upcoming_topics (Text)
- trainer_remarks (Text)

**Sample Data:**
| batch | week_start | completed_topics | upcoming_topics | trainer_remarks |
|-------|------------|-------------------|-----------------|-----------------|
| Batch-A | 2024-12-09 | Python Basics, Data Structures | OOP Concepts | Good progress overall |
| Batch-B | 2024-12-09 | Introduction to ML | Supervised Learning | Students need more practice |

---

## Important Notes

1. **Column Names:** Use EXACT column names as specified above (case-sensitive)
2. **Data Types:** Ensure data types match the specifications
3. **Privacy:** Use fictional data for testing. Never use real student data without proper authorization
4. **Access Control:** Restrict spreadsheet access to authorised staff only
5. **Backup:** Enable version history and regular backups

## Share Settings

When sharing the spreadsheet with n8n:
1. Click "Share" button
2. Add the service account email from your Google Cloud project
3. Grant "Editor" permissions
4. For Gmail integration, ensure the email account has proper permissions

## Next Steps

After creating the spreadsheet:
1. Note down the Spreadsheet ID (from the URL: `docs.google.com/spreadsheets/d/[SPREADSHEET_ID]/edit`)
2. Configure n8n Google Sheets credential with this spreadsheet ID
3. Proceed with workflow setup
