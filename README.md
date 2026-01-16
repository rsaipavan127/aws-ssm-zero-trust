# AWS EC2 Zero-Trust Access Using Systems Manager (SSM)

This repository documents how to configure **AWS EC2 instances for zero-trust access** using **AWS Systems Manager (SSM)** instead of SSH.  
It includes step-by-step setup, verification, and best practices for secure, auditable access.

---

## Overview

Traditionally, EC2 access uses **SSH** and Security Groups, which:

- Require inbound ports (attack surface)  
- Depend on IP addresses (fragile, non-scalable)  
- Are hard to audit  

With **SSM and IAM-based access**, we can:

- Eliminate SSH entirely  
- Enforce **identity-based access**  
- Enable full **audit logging**  
- Achieve production-ready **zero-trust** configuration  

---

## Steps Taken

### 1. Launch EC2 Instance

- Amazon Linux 2 AMI  
- Temporary Security Group with SSH (for initial setup)  

---

### 2. Attach IAM Role

- IAM Role: `SSM-test`  
- Policy: `AmazonSSMManagedInstanceCore`  
- This allows EC2 to communicate securely with SSM  

**Tip:** Without this, SSM agent cannot authenticate the instance.

---

### 3. Enable IMDSv2

- **Instance Metadata Service:** Enabled  
- **Require IMDSv2:** Yes (secure)  
- **Hop limit:** 2  

**Reason:** IMDSv2 prevents SSRF attacks and enforces secure identity flow.

---

### 4. Verify SSM Agent

**Check agent status:**


sudo systemctl status amazon-ssm-agent

### 5. Verify IAM Role from Inside EC2 (IMDSv2)

Step 1: Get token
```bash
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
```

### Step 2: Query IAM role
```bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/info
```

### Expected output:

{
  "InstanceProfileArn": "arn:aws:iam::123456789012:instance-profile/SSM-test",
  "InstanceProfileId": "AIPAXXXXXXXXX"
}


✅ Confirms EC2 can retrieve credentials securely.

### 6. Restart SSM Agent
sudo systemctl restart amazon-ssm-agent


⏳ Wait 2–3 minutes

Forces re-registration

Ensures instance appears in Systems Manager → Managed Nodes

### 7. Remove SSH Completely

Go to EC2 → Security Groups → Inbound rules

Delete SSH rule (port 22)

Save

Test:

ssh ec2-user@<public-ip>


❌ Should fail

Connect via SSM — it should still work ✅

### 8. Enable Session Manager Logging (Optional but Recommended)

Systems Manager → Session Manager → Preferences

Enable CloudWatch Logs

Optional: Enable S3 bucket logging

Benefit: Full auditing of every session

Key Takeaways:

Removed unnecessary attack surface (SSH port closed)

Enforced IAM-based identity for EC2 access

Enabled full session logging for auditing

Applied production-ready zero-trust security design