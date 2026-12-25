# QUICK SETUP GUIDE - AI Institute Management System

## 🚀 How to Make This Project Work

This guide will help you set up the entire AI Institute Management System and demonstrate it to your teacher.

---

## 📋 PREREQUISITES

### Required Software
1. **Docker Desktop** - Download from https://www.docker.com/products/docker-desktop
2. **Google Account** - For Google Sheets, Gmail, Google Docs
3. **OpenAI API Key** - Get from https://platform.openai.com (or use free alternative)

### Time Required
- Setup: 30-45 minutes
- Demonstration preparation: 15 minutes

---

## STEP 1: START N8N (5 minutes)

### Option A: Using Docker Desktop (Recommended)

1. **Start Docker Desktop**
   - Open Docker Desktop from Windows Start menu
   - Wait for it to fully start (Docker icon in system tray)

2. **Run n8n**
   - Open Command Prompt or PowerShell
   - Navigate to project folder:
     ```bash
     cd "C:\Users\saavi\Desktop\sm projet"
     ```
   - Run this command:
     ```bash
     docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
     ```
   - Wait for n8n to start (shows "Editor is now accessible via: http://localhost:5678")

3. **Access n8n**
   - Open browser: http://localhost:5678
   - Create your admin account
   - Sign in

### Option B: Using n8n Cloud (Easier)

1. Go to https://n8n.io/cloud
2. Sign up for free account
3. Sign in
4. Skip to Step 3

---

## STEP 2: CREATE GOOGLE SHEETS DATABASE (10 minutes)

1. **Go to Google Sheets**
   - Visit https://sheets.google.com
   - Sign in with your Google account

2. **Create New Spreadsheet**
   - Click "Blank"
   - Name it: `AI_Institute_Management`
   - Click "Create"

3. **Create Tabs**
   - At the bottom, click "+" to add sheets
   - Create 7 tabs with these EXACT names:
     - `Students`
     - `Enquiries`
     - `Knowledge_Base`
     - `Attendance`
     - `Fees`
     - `Payments`
     - `Weekly_Progress`

4. **Add Column Headers** (Row 1 in each tab)

   **Students Tab:**
   ```
   student_id | name | email | contact | batch | status | created_at
   ```

   **Enquiries Tab:**
   ```
   enquiry_id | student_name | email | message | category | confidence | status | created_at
   ```

   **Knowledge_Base Tab:**
   ```
   category | question | verified_answer | source | last_verified
   ```

   **Attendance Tab:**
   ```
   student_id | date | batch | status | marked_by
   ```

   **Fees Tab:**
   ```
   student_id | total_fees | paid_amount | pending_amount | updated_at
   ```

   **Payments Tab:**
   ```
   payment_id | student_id | amount | payment_date | reference | status
   ```

   **Weekly_Progress Tab:**
   ```
   batch | week_start | completed_topics | upcoming_topics | trainer_remarks
   ```

5. **Import Sample Data**
   - Go to the `PROJECT_SUBMISSION` folder
   - Open the CSV files
   - Copy data from each CSV file
   - Paste into corresponding Google Sheets tab
   - OR use: File → Import → Upload

6. **Get Spreadsheet ID**
   - Look at the URL in your browser
   - Format: `https://docs.google.com/spreadsheets/d/[SPREADSHEET_ID]/edit`
   - Copy the [SPREADSHEET_ID] part
   - Save it for Step 4

---

## STEP 3: CONFIGURE GOOGLE CREDENTIALS (10 minutes)

### 3.1 Create Google Cloud Project

1. Go to https://console.cloud.google.com
2. Click "Select a project" → "New Project"
3. Name it: `n8n-Institute-Management`
4. Click "Create"

### 3.2 Enable APIs

1. In Google Cloud Console, search for "APIs & Services"
2. Click "Library"
3. Search and enable these APIs one by one:
   - **Google Sheets API**
   - **Gmail API**
   - **Google Docs API** (optional for Workflow 5)

### 3.3 Create OAuth2 Credentials

1. Go to APIs & Services → Credentials
2. Click "Create Credentials" → "OAuth client ID"
3. Application type: **Web application**
4. Name: `n8n Client`
5. Authorized redirect URIs: Add `http://localhost:5678/oauth2/callback`
6. Click "Create"
7. Download the JSON file
8. Save it securely

### 3.4 Configure Google Sheets in n8n

1. In n8n, click "Credentials" in left sidebar
2. Click "Add Credential"
3. Search for "Google Sheets OAuth2 API"
4. Select "OAuth2"
5. Upload the JSON file you downloaded
6. Complete the OAuth flow (click authorize)
7. Name the credential: `google-sheets-credential`

### 3.5 Configure Gmail in n8n

1. In n8n, click "Credentials" → "Add Credential"
2. Search for "Gmail OAuth2 API"
3. Select "OAuth2"
4. Upload the same JSON file
5. Complete the OAuth flow
6. Name the credential: `gmail-credential`

### 3.6 Configure Google Docs (Optional)

1. In n8n, click "Credentials" → "Add Credential"
2. Search for "Google Docs OAuth2 API"
3. Select "OAuth2"
4. Upload the same JSON file
5. Complete the OAuth flow
6. Name the credential: `google-docs-credential`

---

## STEP 4: CONFIGURE OPENAI API (5 minutes)

### 4.1 Get OpenAI API Key

1. Go to https://platform.openai.com
2. Sign in or create account
3. Click "API Keys" → "Create new secret key"
4. Name it: `n8n Institute Management`
5. Copy the API key (starts with `sk-...`)
6. Save it securely

### 4.2 Configure OpenAI in n8n

1. In n8n, click "Credentials" → "Add Credential"
2. Search for "OpenAI API"
3. Enter your API key
4. Name the credential: `openai-credential`
5. Click "Save"

---

## STEP 5: IMPORT WORKFLOWS (5 minutes)

1. In n8n, click "Workflows" in left sidebar
2. Click the "+" button or "Import from File"
3. Import these 6 files one by one (in this order):
   - `Error_Handler.json`
   - `02_Student_Registration.json`
   - `01_AI_Student_Enquiry_Support.json`
   - `03_Student_Attendance_Tracking.json`
   - `04_Student_Fees_And_Payments.json`
   - `05_AI_Weekly_Progress_Report.json`

Each import:
- Select the JSON file from `PROJECT_SUBMISSION` folder
- Click "Import"
- Wait for workflow to load

---

## STEP 6: UPDATE CONFIGURATION (10 minutes)

### 6.1 Update Spreadsheet ID

For EACH workflow:

1. Click on the workflow
2. Click on each **Google Sheets** node
3. Find the **"Sheet ID"** field
4. Replace `YOUR_SPREADSHEET_ID` with your actual spreadsheet ID
5. Click "Save" on the node

**Do this for all Google Sheets nodes in all workflows.**

### 6.2 Update Email Addresses

For each **Gmail** node:

1. Click on the Gmail node
2. Find the **"To Email"** field
3. Replace placeholder emails:
   - `admin@institute.com` → Your actual email
   - `staff@institute.com` → Your staff email
4. Click "Save"

### 6.3 Verify Credentials

For each external integration node:
- Google Sheets nodes → Should show `google-sheets-credential`
- Gmail nodes → Should show `gmail-credential`
- LLM nodes → Should show `openai-credential`
- Google Docs nodes → Should show `google-docs-credential`

### 6.4 Save All Workflows

- Click the "Save" button (floppy disk icon) for each workflow
- Make sure no unsaved changes remain

---

## STEP 7: TEST WORKFLOWS (10 minutes)

### Test Workflow 1: Student Enquiry

1. Open Workflow 1
2. Click "Execute Workflow"
3. It will ask for form data (activate the form first)
4. Open the form URL
5. Submit a test enquiry:
   - Name: Test Student
   - Email: test@example.com
   - Message: What courses do you offer?
6. Check Google Sheets Enquiries tab for the record
7. Check if email was sent (check your email)

### Test Workflow 2: Student Registration

1. Open Workflow 2
2. Activate the form
3. Submit test registration:
   - Name: John Doe
   - Email: john@example.com
   - Contact: 9876543210
   - Course: Data Science
   - Batch: Batch-A
4. Check Google Sheets Students tab for the record
5. Check Google Sheets Fees tab for the fee record
6. Check for confirmation email

### Test Workflow 3: Attendance

1. Open Workflow 3
2. Activate the form
3. Submit test attendance:
   - Student ID: (use a real ID from Students tab)
   - Date: Today's date
   - Batch: Batch-A
   - Status: Present
   - Trainer Email: your email
4. Check Google Sheets Attendance tab

### Test Workflow 4: Fees

1. Open Workflow 4
2. Activate the form
3. Submit test payment:
   - Student ID: (use a real ID)
   - Amount: 5000
   - Date: Today's date
   - Reference: TEST123
   - Status: Verified
4. Check Google Sheets Payments tab
5. Check Google Sheets Fees tab for updated amounts

### Test Workflow 5: Weekly Report

1. Open Workflow 5
2. Click "Execute Workflow" (manually trigger)
3. Check Google Sheets Weekly_Progress tab
4. Check if Google Doc was created (if configured)
5. Check if email was sent

---

## STEP 8: PREPARE FOR DEMONSTRATION (5 minutes)

### Get Form URLs

1. In n8n, for each workflow with a form:
   - Click on the Form Trigger node
   - Copy the "Form URL"
   - Save these URLs for your demo

### Open Required Tabs

1. Open Google Sheets in browser
2. Keep these tabs open for demo:
   - Students
   - Enquiries
   - Attendance
   - Fees
   - Payments
   - Weekly_Progress

### Prepare Test Data

Have these ready to enter during demo:
- Test student name: Alice
- Test email: alice@example.com
- Test enquiry: "What are the course fees?"
- Test payment amount: 5000

---

## DEMONSTRATION CHECKLIST

Before your presentation, verify:

- [ ] n8n is running (http://localhost:5678 accessible)
- [ ] Google Sheets is open with all tabs
- [ ] Sample data is imported
- [ ] All 6 workflows are imported
- [ ] Spreadsheet ID is updated in all nodes
- [ ] Email addresses are updated
- [ ] Credentials are configured
- [ ] Form URLs are saved
- [ ] At least 2 workflows tested successfully

---

## COMMON ISSUES AND SOLUTIONS

### Issue: Docker Desktop won't start
**Solution:** Restart computer, ensure Docker Desktop is installed and running

### Issue: n8n not accessible at localhost:5678
**Solution:** Check if Docker container is running: `docker ps`
If not, start it again with the docker command

### Issue: OAuth2 flow fails
**Solution:** Ensure redirect URI matches: `http://localhost:5678/oauth2/callback`

### Issue: "Credential not found" error
**Solution:** Check credential names match exactly: `google-sheets-credential`, `gmail-credential`, `openai-credential`

### Issue: Workflow fails with "Spreadsheet not found"
**Solution:** Verify spreadsheet ID is correct and you have shared access with the service account

### Issue: Forms not activating
**Solution:** Click the Form Trigger node, then click "Activate" button

### Issue: No email received
**Solution:** Check Gmail sent folder, verify recipient email is correct

---

## AFTER DEMONSTRATION

### To Stop n8n

```bash
docker stop n8n
```

### To Start n8n Again

```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

### To Delete Everything

```bash
docker stop n8n
docker volume rm n8n_data
```

---

## NEED HELP?

If you encounter any issues:

1. Check the comprehensive documentation in the PROJECT_SUBMISSION folder
2. Review the DEPLOYMENT_GUIDE.md file
3. Check the COMPREHENSIVE_AUDIT_REPORT.md for known issues
4. Visit n8n documentation: https://docs.n8n.io
5. Visit n8n community: https://community.n8n.io

---

## TIPS FOR SUCCESS

✅ **Do the setup 1-2 days before your presentation**
✅ **Test everything at least once**
✅ **Have screenshots ready as backup**
✅ **Keep the guide open during demo**
✅ **Practice the demo script 2-3 times**
✅ **Prepare answers for viva questions**

---

**Good luck with your presentation!**
