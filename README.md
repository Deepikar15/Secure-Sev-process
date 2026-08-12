# 📋 Sev Incident Handling SOP — HCP Vault

A step-by-step standard operating procedure for handling severity incidents on HCP Vault.

---

## 🚨 1. Acknowledge the Call
- Ack the call by pressing the number on the alerting system.

---

## 📩 2. Create a Bridge & Send First Response
1. Create a **Teams bridge link**.
2. Open the **CSP ticket**.
3. Send the first response using the template below:

> *Hi [Customer Name], thank you for submitting the ticket. My name is [Your Name], and I will be assisting you as the support engineer. Please join the call using the bridge link below so we can review the issue in detail and proceed with troubleshooting. If there is an existing bridge already in progress, please let me know and I will join that instead.*
>
> *(Attach the bridge call link)*

---

## 📞 3. Join the Call & Gather Information
Introduce yourself and collect answers to the following:

- What is the **issue** (error, error code)?
- What is the **business impact**?
- How **long** has the issue been ongoing?
- Were there any **recent changes** made to the infrastructure that might have caused this?

**For Vault-specific issues:**
- Verify **cluster health**, **CPU usage**, **memory usage**, and **Raft usage** from the Admin UI.
- Inform the customer while you are verifying.

---

## 📝 4. Start Preparing the CAN Report
Edit the header with:
- PO / FO
- Issue description
- Customer sentiment
- Error & error code
- Troubleshooting steps and findings
- Next action steps

---

## 🔍 5. Read Logs
- Try reading logs if you have access.

---

## 📣 6. Page the Escalation Manager (EM)
- Page the EM if they are not already in the channel.
- Go to **Slack → `#hashi-ocm-escalations`**
- Click on the **Workflow** and fill in:
  - **Incident Name:** [XX]
  - **Customer Name / Account**
  - **HashiCorp Product:** HCP Vault
  - **HashiCorp Team:** GS | HCP | EM

---

## 📊 7. Update Business Impact to EM
- Share the business impact details with the EM.
- Ask EM to **page engineering** and **update the customer**.

---

## 🔧 8. Continue Troubleshooting
- Continue troubleshooting with engineering.
- Keep the **Slack Sev channel** updated throughout.
- Create a skill case to engage the SME for troubleshooting support, then manually assign it to the appropriate regional SME.

> **Note:** After the skill case is created, update the case owner to the regional SME. This step is required because the system routes newly created skill cases to the queue even when a specific assignee is selected during creation.

---

## 🕐 9. Hourly Ticket Updates
- Update the ticket and sev slack **every hour** with:
  - Troubleshooting steps taken
  - Next steps

---

## 📉 10. Downgrading Severity
- If the sev needs to be dropped:
  1. Send a **public post** for customer confirmation.
  2. Then downgrade the severity using below macro:

> *Thank you for your update. Based on your confirmation, we will proceed with downgrading the case severity to Sev 2 / Sev 3, as the immediate impact has reduced and the environment appears stable at this time. If you experience a full outage or the impact increases at any point, you can always request a severity change and we will adjust it immediately.*

---

## 📋 11. After the Call
- Post a **call summary** as a public post.
- Provide the **fix**, **RCA**, and follow up for **three days** to ensure all questions are answered.
- **Inform and engage SME / Manager** if customer sentiment is negative.

---

## 🔄 12. Hand-off to Another Region

After downgrading the case to Sev 2 or Sev 3, hand off the ticket to the next region for continued monitoring until closure — even if the RCA or action items are still pending.

### When to hand off:

- After downgrading the case to Sev 2 or Sev 3, hand off the ticket to the next region for continued monitoring until closure — even if the RCA or action items are still pending.

> **Note:** Use the Handoff macro along with the keyword **`handoff:IND`** to complete the regional transition.

### Hand-off steps during the on-going SEV
1. Let the **customer know** a hand-off is happening.
2. Check the next region's on-call engineer:
   👉 [https://oncallmanager.ibm.com/cemui/manage/who_is_working](https://oncallmanager.ibm.com/cemui/manage/who_is_working)
3. **Ping them in the Slack sev channel — DO NOT ping them personally via Slack.**
4. If needed, hop on a call or brief them via the Slack sev channel.
5. Prepare **hand-off notes** and update keywords:
   - `hand-off`, `sev 1`, `FO/PO`, `sev standard`
6. Update the **Slack channel** and **drop off the call**.
7. Assign the incident via the **mobile app**:
   - Open **Oncall App → Your Incident**
   - Tap the **blue circle (bottom right)** with two lines
   - Under **Search Groups → Show All → GS | HCP | INDIA**
   - Select the user → **Assign**

---

*This SOP is maintained for internal reference. Please keep it updated as processes evolve.*
