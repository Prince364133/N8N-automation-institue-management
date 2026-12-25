# Deployment Guide - AI Institute Management System

## Prerequisites

- Node.js v18+ (for local installation)
- Docker Desktop (for Docker deployment)
- Google Cloud account (for API credentials)
- OpenAI API key (or other LLM provider)

## Deployment Options

### Option 1: Docker Deployment (Recommended)

#### Step 1: Install Docker Desktop
1. Download Docker Desktop from https://www.docker.com/products/docker-desktop
2. Install and start Docker Desktop
3. Verify installation: `docker --version`

#### Step 2: Run n8n with Docker
```bash
# Basic deployment
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n

# With environment variables (recommended)
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=your_secure_password \
  -e N8N_HOST=localhost \
  -e N8N_PORT=5678 \
  -e N8N_PROTOCOL=http \
  n8nio/n8n
```

#### Step 3: Access n8n
- Open browser: http://localhost:5678
- Create admin account
- Import workflows

#### Step 4: Configure Persistent Storage
The above command uses a Docker volume. To persist data:
```bash
# Create volume
docker volume create n8n_data

# Verify volume
docker volume ls

# Backup volume
docker run --rm -v n8n_data:/data -v $(pwd):/backup alpine tar czf /backup/n8n-backup.tar.gz /data
```

#### Step 5: Docker Compose (Optional)
Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    container_name: n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=your_secure_password
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://localhost:5678/
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Run with:
```bash
docker-compose up -d
```

#### Step 6: Stop and Start
```bash
# Stop
docker stop n8n

# Start
docker start n8n

# Remove container
docker rm n8n

# View logs
docker logs n8n
```

---

### Option 2: n8n Cloud Deployment

#### Step 1: Sign Up
1. Go to https://n8n.io/cloud
2. Create account
3. Choose plan (Free tier available)

#### Step 2: Create Workspace
1. Create new workspace
2. Set workspace name
3. Configure region

#### Step 3: Import Workflows
1. Navigate to Workflows
2. Click "Import from File"
3. Upload workflow JSON files
4. Configure credentials in cloud UI

#### Step 4: Configure Credentials
n8n Cloud has built-in credential management:
- Google Sheets
- Gmail
- Google Docs
- OpenAI (and other LLMs)

#### Step 5: Activate Workflows
1. Review each workflow
2. Update spreadsheet IDs
3. Test with sample data
4. Activate when ready

#### Advantages of n8n Cloud
- No server management
- Automatic updates
- Built-in SSL
- Scalable infrastructure
- Team collaboration features

---

### Option 3: Local Installation

#### Step 1: Install Node.js
1. Download from https://nodejs.org
2. Install version 18 or higher
3. Verify: `node --version` and `npm --version`

#### Step 2: Install n8n Globally
```bash
npm install -g n8n
```

#### Step 3: Start n8n
```bash
n8n start
```

#### Step 4: Access n8n
- Open browser: http://localhost:5678
- Create admin account
- Import workflows

#### Step 5: Configure as Service (Windows)
1. Create `n8n-service.bat`:
```batch
@echo off
cd C:\path\to\n8n
n8n start
```

2. Use Task Scheduler to run at startup

#### Step 6: Configure as Service (Linux/Mac)
```bash
# Create systemd service
sudo nano /etc/systemd/system/n8n.service
```

Add:
```ini
[Unit]
Description=n8n
After=network.target

[Service]
Type=simple
User=your_user
WorkingDirectory=/home/your_user
ExecStart=/usr/bin/n8n start
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable:
```bash
sudo systemctl enable n8n
sudo systemctl start n8n
```

---

## Google Cloud Setup

### Step 1: Create Google Cloud Project
1. Go to https://console.cloud.google.com
2. Create new project
3. Note project ID

### Step 2: Enable APIs
Enable the following APIs:
- Google Sheets API
- Gmail API
- Google Docs API (optional)

### Step 3: Create OAuth2 Credentials
1. Go to APIs & Services → Credentials
2. Create OAuth2 client ID
3. Application type: Web application
4. Add authorized redirect URI: `http://localhost:5678/oauth2/callback`
5. Download JSON credentials file

### Step 4: Configure in n8n
1. Open n8n
2. Go to Credentials
3. Add Google Sheets OAuth2
4. Upload credentials JSON
5. Complete OAuth flow
6. Repeat for Gmail and Google Docs

---

## OpenAI API Setup

### Step 1: Get API Key
1. Go to https://platform.openai.com
2. Create account
3. Navigate to API Keys
4. Create new API key
5. Copy and save securely

### Step 2: Configure in n8n
1. Open n8n
2. Go to Credentials
3. Add OpenAI API
4. Enter API key
5. Save

### Alternative LLM Providers
- Anthropic Claude
- Cohere
- Google PaLM
- Local LLMs (Ollama)

---

## Workflow Configuration

### Update Spreadsheet ID
In each workflow, replace `YOUR_SPREADSHEET_ID` with your actual Google Sheets ID:
1. Open Google Sheet
2. Copy ID from URL: `docs.google.com/spreadsheets/d/[SPREADSHEET_ID]/edit`
3. Update in all Google Sheets nodes

### Configure Email Addresses
Update email addresses in Gmail nodes:
- `admin@institute.com` → Your admin email
- `staff@institute.com` → Your staff email
- Student emails → Will be dynamic from form data

### Configure LLM Prompts
Review and customize AI prompts in LLM nodes:
- Classification prompt
- Response generation prompt
- Report generation prompt

---

## Security Configuration

### Enable Basic Auth (Docker)
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=your_secure_password \
  n8nio/n8n
```

### Enable HTTPS (Production)
Use reverse proxy (nginx, Apache, Traefik):
```nginx
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:5678;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Environment Variables
Set these in production:
- `N8N_ENCRYPTION_KEY`: Generate with `openssl rand -hex 32`
- `N8N_BASIC_AUTH_PASSWORD`: Strong password
- `WEBHOOK_URL`: Your public URL

---

## Testing Before Production

### 1. Test with Sample Data
Import sample CSV files into Google Sheets tabs

### 2. Test Each Workflow
- Workflow 1: Submit enquiry form
- Workflow 2: Register student
- Workflow 3: Mark attendance
- Workflow 4: Record payment
- Workflow 5: Trigger weekly report

### 3. Verify Integrations
- Google Sheets read/write
- Gmail sending
- LLM responses
- Google Docs creation

### 4. Check Error Handling
- Trigger intentional errors
- Verify error logging
- Check error notifications

---

## Production Checklist

- [ ] Docker/n8n installed and running
- [ ] Google Cloud project created
- [ ] All APIs enabled
- [ ] OAuth2 credentials configured
- [ ] OpenAI API key configured
- [ ] Google Sheets created with all tabs
- [ ] Sample data imported
- [ ] All workflows imported
- [ ] Spreadsheet IDs updated
- [ ] Email addresses configured
- [ ] Workflows tested with sample data
- [ ] Error handler configured
- [ ] Basic auth enabled
- [ ] HTTPS configured (if public)
- [ ] Backup strategy in place
- [ ] Monitoring configured

---

## Backup and Restore

### Backup n8n Data
```bash
# Docker volume backup
docker run --rm -v n8n_data:/data -v $(pwd):/backup alpine tar czf /backup/n8n-backup.tar.gz /data

# Local installation backup
tar -czf n8n-backup.tar.gz ~/.n8n
```

### Restore n8n Data
```bash
# Docker volume restore
docker run --rm -v n8n_data:/data -v $(pwd):/backup alpine tar xzf /backup/n8n-backup.tar.gz -C /

# Local installation restore
tar -xzf n8n-backup.tar.gz -C ~/
```

### Export Workflows
1. Open each workflow
2. Click "Download"
3. Save JSON files
4. Store in version control

---

## Monitoring

### n8n Built-in Monitoring
- Executions tab shows workflow runs
- Filter by status (success, error)
- View execution details

### External Monitoring (Optional)
- Prometheus metrics
- Grafana dashboards
- Alert notifications

---

## Scaling

### Docker Scaling
```bash
# Multiple instances with load balancer
docker-compose up -d --scale n8n=3
```

### n8n Cloud Scaling
- Automatic scaling included
- Upgrade plan for more resources

---

## Troubleshooting Deployment

### Docker Issues
**Container won't start:**
```bash
# Check logs
docker logs n8n

# Remove and recreate
docker rm n8n
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

**Port already in use:**
```bash
# Change port
docker run -it --rm --name n8n -p 5679:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

### Credential Issues
**OAuth2 flow fails:**
- Verify redirect URI matches
- Check credentials JSON is valid
- Ensure APIs are enabled

**API key issues:**
- Verify API key is correct
- Check account has credits
- Review API quotas

### Workflow Issues
**Spreadsheet not found:**
- Verify spreadsheet ID
- Check sharing permissions
- Ensure service account has access

**Email not sending:**
- Verify Gmail credentials
- Check email quotas
- Review recipient address

---

## Support Resources

- n8n Documentation: https://docs.n8n.io
- n8n Community: https://community.n8n.io
- Google Cloud Docs: https://cloud.google.com/docs
- OpenAI Docs: https://platform.openai.com/docs

---

## Next Steps

After deployment:
1. Complete testing checklist
2. Train staff on forms and workflows
3. Set up monitoring
4. Configure backup schedule
5. Document customizations
6. Plan for updates
