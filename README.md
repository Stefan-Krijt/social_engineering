# BMW Production Line 3 Phishing Simulation Demo

Complete setup guide for running a phishing awareness demonstration using Gophish and MailHog.

## Prerequisites

- Gophish (download from https://github.com/gophish/gophish/releases)
- Docker (with MailHog image pulled)
- The HTML template files from this repo:
  - `email-template.html`
  - `landing-page.html`

---

## Step 1: Start MailHog (Email Catcher)

MailHog will intercept all emails sent by Gophish so you can view them without actually sending them.

### Start MailHog in Docker:

```bash
sudo docker run -d \
  --name mailhog \
  -p 1025:1025 \
  -p 8025:8025 \
  mailhog/mailhog
```

**MailHog is now running:**
- SMTP server: `172.17.0.1:1025` (for Gophish to connect to)
- Web UI: `http://localhost:8025` (to view captured emails)

---

## Step 2: Start Gophish

Extract the Gophish archive and run the binary:

```bash
cd /path/to/gophish
chmod +x gophish
./gophish
```

**Gophish will output:**
```
[*] Listening on 0.0.0.0:3333
[*] Listening on 0.0.0.0:8080
```

- Admin panel: `https://localhost:3333` (default password: `gophish`)
- Phishing server: `http://localhost:8080`

Access the admin panel and log in with the default credentials.

---

## Step 3: Create the SMTP Sending Profile

In Gophish admin panel: **Sending Profiles → New Profile**

| Setting | Value |
|---------|-------|
| **Name** | `MailHog Local` |
| **From** | `production-systems@bmwgroup.com` |
| **Host** | `172.17.0.1:1025` |
| **Username** | (leave blank) |
| **Password** | (leave blank) |
| **Use TLS** | unchecked |

Click **Send Test Email** to verify. You should see a test email appear in MailHog at `http://localhost:8025`.

---

## Step 4: Create the Email Template

In Gophish admin panel: **Email Templates → New Template**

| Setting | Value |
|---------|-------|
| **Name** | `BMW Maintenance Email` |
| **Subject** | `Maintenance Package Update Required – Production Line 3` |
| **HTML** | (copy contents of `email-template.html`) |
| **Text** | (leave blank) |

Paste the entire HTML from `email-template.html` into the HTML field. Do not modify it.

Click **Save**.

---

## Step 5: Create the Landing Page

In Gophish admin panel: **Landing Pages → New Page**

| Setting | Value |
|---------|-------|
| **Name** | `BMW Maintenance Portal` |
| **HTML** | (import `landing-page.html`) |
| **Capture Submitted Data** | ✓ checked |
| **Capture Passwords** | ✓ checked |
| **Redirect URL** | (leave blank) |

Click **Import File** and select `landing-page.html`. The redirect is handled by JavaScript in the page.

Click **Save**.

---

## Step 6: Create a User Group

In Gophish admin panel: **Users & Groups → New Group**

| Setting | Value |
|---------|-------|
| **Name** | `BMW Production Line 3` |

Click **Add Target** and add your test recipients:

| First Name | Last Name | Email | Position |
|-----------|-----------|-------|----------|
| John | Smith | john.smith@bmwgroup.com | Production Technician |
| Maria | Mueller | maria.mueller@bmwgroup.com | Shift Supervisor |
| Klaus | Weber | klaus.weber@bmwgroup.com | Maintenance Lead |

(Use any email addresses — MailHog will capture them all)

Click **Save**.

---

## Step 7: Create the Campaign

In Gophish admin panel: **Campaigns → New Campaign**

| Setting | Value |
|---------|-------|
| **Campaign Name** | `BMW Production Line 3 Demo` |
| **Email Template** | `BMW Maintenance Email` |
| **Landing Page** | `BMW Maintenance Portal` |
| **URL** | `http://localhost:8080` |
| **Launch Date** | (today or schedule later) |

### SMTP Settings:
| Setting | Value |
|---------|-------|
| **Send by Email** | ✓ checked |
| **Sending Profile** | `MailHog Local` |

Click **Save** and then **Launch Campaign**.

---

## Step 8: View Results

### View Emails in MailHog:
Open `http://localhost:8025` in your browser. You'll see all emails sent by Gophish.

### View Phishing Results in Gophish:
- **Campaigns** → select your campaign
- **Results** tab shows:
  - ✉️ Emails sent
  - 👁️ Emails opened
  - 🔗 Links clicked
  - 💻 Credentials submitted
  - 🚨 Emails reported

---

## Testing the Full Flow

1. **Open MailHog** (`http://localhost:8025`)
2. **Find the BMW maintenance email** in the inbox
3. **Click "Access Maintenance Package"** button
4. **Sign in with any credentials** (e.g., `Q123456` / `password`)
5. **You will see:**
   - Fake "Incorrect password" error
   - 1 second delay
   - "Verifying credentials…" overlay with progress bar
   - Redirect to `https://www.bmwgroup.com`

6. **Check Gophish results:**
   - Email opened ✓
   - Link clicked ✓
   - Credentials captured ✓

---

## Demo Talking Points

- **Email realism**: Authentic BMW branding, internal tone, urgency
- **Social engineering**: Time-sensitive maintenance window creates pressure
- **Credential harvesting**: Login portal looks legitimate with SSL/TLS messaging
- **User experience**: Fake error and redirect make it feel like a real failed login
- **Tracking**: Gophish captures open rates, click rates, and credentials

---

## Cleanup

### Stop MailHog:
```bash
sudo docker stop mailhog
sudo docker rm mailhog
```

### Stop Gophish:
Press `Ctrl+C` in the Gophish terminal.

---

## File Structure

```
phishing-demo/
├── README.md (this file)
├── email-template.html
├── landing-page.html
└── gophish-config.md (optional reference)
```

---

## Important Notes

- ⚠️ **This is for authorized security awareness training only**
- All emails are captured locally by MailHog — nothing sent to external servers
- The demo runs entirely on `localhost`
- After the demo, delete the campaign and landing page from Gophish
- Document all results for training reports

---

## Troubleshooting

### "Max connection attempts exceeded" when sending test email
**Solution:** Make sure MailHog is running and use `172.17.0.1:1025` (not `localhost:1025`)

### Landing page shows blank or errors
**Solution:** Make sure `landing-page.html` is properly uploaded. Check browser console (F12) for JavaScript errors.

### Email not arriving in MailHog
**Solution:** Check Gophish logs for SMTP errors. Verify the sending profile is correctly configured.

### Redirect not working
**Solution:** The redirect is handled by JavaScript in `landing-page.html`. Make sure the page is served from `http://localhost:8080` with correct URL parameter.

---

## References

- Gophish Documentation: https://docs.getgophish.com
- MailHog GitHub: https://github.com/mailhog/MailHog
