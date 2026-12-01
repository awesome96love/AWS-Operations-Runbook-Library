# AWS-VPC-001 — Creating a VPC

**Primary service:** Amazon VPC  
**Related services:** Amazon EC2, IAM, AWS Secrets Manager (application dependency)  
**Environment:** AWS Academy Learner Lab · `us-east-1` (observed test session; do not change assigned Region)  
**Validation:** Prior lab session scored 50/50; this revised runbook has not been independently rerun.  
**Source:** *Guided Lab: Creating a VPC*, AWS Academy, 8-page PDF, steps 1–61.

> **NETC 3300 submission:** Take screenshots **after Step 16** and **after Step 57**. Put the two images in your separate college submission Word document. This runbook is the operational checklist, not the submission document.

## Notepad — capture current lab values

- [ ] Open **Notepad** before starting. Copy the entire block below into a new note. As AWS creates each resource, copy its actual value from the console and paste after the matching `=`. Keep this note open during the lab; **do not reuse IDs from earlier attempts**.

```text
VPC_ID=
PUBLIC_SUBNET_ID=
PRIVATE_SUBNET_ID=
INTERNET_GATEWAY_ID=
PUBLIC_ROUTE_TABLE_ID=
SECURITY_GROUP_ID=
EC2_INSTANCE_ID=
EC2_PUBLIC_IPV4_DNS=
```

**Copyable configuration values** are provided in separate code blocks at their steps. Copy the value itself, not its label. The Notepad block above is for **AWS-generated session values**, not fixed CIDRs or names.

## 1. Start the lab — Original Steps 1–3

- [ ] **1.** In AWS Academy, choose **Start Lab**. If time expires later, choose **Start Lab** again to extend the lab timer, as the guide directs.
- [ ] **2.** When the circle next to **AWS** turns green, select it to open the AWS Management Console. Allow browser pop-ups if blocked.
- [ ] **3.** Arrange the AWS Console and instructions side by side. **Do not change the assigned Region.**

## 2. Create Lab VPC — Original Steps 4–12

- [ ] **4.** AWS Console search → **VPC**. The guide requires manually creating VPC components rather than using the complete VPC wizard.
- [ ] **5.** VPC left navigation → **Your VPCs**.
- [ ] **6.** Select **Create VPC**. In the current console, choose **VPC only** under *Resources to create*.
- [ ] **7.** Set **Name tag** and **IPv4 CIDR** using these copyable values. Leave other settings unchanged unless required:

   **Name tag**
   ```text
   Lab VPC
   ```
   **IPv4 CIDR**
   ```text
   10.0.0.0/16
   ```
- [ ] **8.** Select **Create VPC**. Confirm success. **Copy the new VPC ID from AWS → paste after `VPC_ID=` in Notepad.**
- [ ] **9.** Open the **Tags** tab on the new VPC details page.
- [ ] **10.** Select **Actions → Edit VPC settings**.
- [ ] **11.** Under DNS settings, **select Enable DNS hostnames**. Leave **Enable DNS resolution** selected if already enabled; do not enable Network Address Usage metrics.
- [ ] **12.** Select **Save**. Confirm DNS hostnames is enabled.

## 3. Create subnets — Original Steps 13–23

### 3.1 Public subnet — Steps 13–20

- [ ] **13.** VPC left navigation → **Subnets**.
- [ ] **14.** Select **Create subnet**.
- [ ] **15.** Select **Lab VPC**; choose the **first Availability Zone listed** (not *No preference*). Paste these values:

   **Subnet name**
   ```text
   Public Subnet
   ```
   **IPv4 subnet CIDR**
   ```text
   10.0.0.0/24
   ```
- [ ] **16.** Select **Create subnet**. Confirm **Available** and the expected CIDR. **Copy its subnet ID → paste after `PUBLIC_SUBNET_ID=` in Notepad.**

> 📸 **NETC 3300 — SCREENSHOT 1 (AFTER STEP 16):** Capture the Subnets page showing **Public Subnet**, its `10.0.0.0/24` CIDR, and **Available** state. Save the image for your separate college Word submission **before proceeding**.

- [ ] **17.** Select **Public Subnet**.
- [ ] **18.** Select **Actions → Edit subnet settings**.
- [ ] **19.** Under **Auto-assign IP settings**, select **Enable auto-assign public IPv4 address**.
- [ ] **20.** Select **Save**. Confirm the setting was saved.

### 3.2 Private subnet — Steps 21–23

- [ ] **21.** Select **Create subnet**.
- [ ] **22.** Select **Lab VPC** and the **same AZ as Public Subnet**. Do **not** enable automatic public IPv4 assignment. Paste:

   **Subnet name**
   ```text
   Private Subnet
   ```
   **IPv4 subnet CIDR**
   ```text
   10.0.2.0/23
   ```
- [ ] **23.** Select **Create subnet**. Confirm both subnets appear under Lab VPC. **Copy the new subnet ID → paste after `PRIVATE_SUBNET_ID=` in Notepad.**

## 4. Create and attach Internet gateway — Original Steps 24–30

- [ ] **24.** VPC left navigation → **Internet gateways**.
- [ ] **25.** Select **Create internet gateway**.
- [ ] **26.** Set **Name tag** to:

   ```text
   Lab IGW
   ```
- [ ] **27.** Select **Create internet gateway**. **Copy the new IGW ID → paste after `INTERNET_GATEWAY_ID=` in Notepad.**
- [ ] **28.** Select **Actions → Attach to VPC**.
- [ ] **29.** Under **Available VPCs**, select **Lab VPC**.
- [ ] **30.** Select **Attach internet gateway**. Confirm **Attached** and the correct Lab VPC ID.

> **Check:** Attachment alone does **not** provide internet access. Complete the public route and subnet association in the next section.

## 5. Configure route tables — Original Steps 31–45

### 5.1 Existing main/private route table — Steps 31–36

- [ ] **31.** VPC left navigation → **Route tables**.
- [ ] **32.** Expand the **VPC** column if necessary to identify the route table for **Lab VPC**.
- [ ] **33.** Select the existing main route table associated with **Lab VPC** (not the default VPC).
- [ ] **34.** In the **Name** column, choose the edit/pencil icon and enter `Private Route Table`.
- [ ] **35.** Select **Save**.
- [ ] **36.** Open **Routes** and confirm `10.0.0.0/16 → local`. Do not change the local route.

### 5.2 New public route table — Steps 37–41

- [ ] **37.** Select **Create route table**; set **Name = Public Route Table** and **VPC = Lab VPC**.
- [ ] **38.** Select **Create route table**. **Copy its ID → paste after `PUBLIC_ROUTE_TABLE_ID=` in Notepad.**
- [ ] **39.** Open **Routes → Edit routes** for the newly created Public Route Table.
- [ ] **40.** Select **Add route**; set **Target type = Internet Gateway**, then select **Lab IGW** (current session). Paste the **Destination**:

   ```text
   0.0.0.0/0
   ```
- [ ] **41.** Select **Save changes**. Confirm **two active routes**: `10.0.0.0/16 → local` and `0.0.0.0/0 → Lab IGW`.

### 5.3 Public subnet association — Steps 42–45

- [ ] **42.** Open the **Subnet associations** tab of **Public Route Table**.
- [ ] **43.** Select **Edit subnet associations**.
- [ ] **44.** Select **Public Subnet only**; do not select Private Subnet.
- [ ] **45.** Select **Save associations**. Verify Public Subnet is explicitly associated with Public Route Table; Private Subnet remains on the main/private route table.

> **Troubleshooting:** If Public Route Table shows only `10.0.0.0/16 → local`, Step 40/41 is not finished. If **Explicit subnet associations** is empty, complete Steps 42–45. The internet gateway showing *Attached* does not prove either setting.

## 6. Create application security group — Original Steps 46–50

- [ ] **46.** VPC left navigation → **Security groups**.
- [ ] **47.** Select **Create security group**.
- [ ] **48.** **Security group name = `App-SG`**; **Description = `Allow HTTP traffic`**; **VPC = Lab VPC** (not the default VPC).
- [ ] **49.** Under **Inbound rules**, select **Add rule**: **Type = HTTP**, **Source = Anywhere-IPv4 (`0.0.0.0/0`)**, optional **Description = `Allow web access`**. HTTP uses TCP port 80. Leave default outbound rules unchanged.
- [ ] **50.** Select **Create security group**. Confirm inbound HTTP/TCP/80 from `0.0.0.0/0`. **Copy its ID → paste after `SECURITY_GROUP_ID=` in Notepad.**

## 7. Launch and test application server — Original Steps 51–57

### 7.1 Launch EC2 — Steps 51–53

- [ ] **51.** AWS Console search → **EC2**.
- [ ] **52.** Select **Launch instance**.
- [ ] **53.** On **Launch an instance**, configure **every** item below, then launch:
  - **Name:** `App Server`
  - **Application and OS Images / Quick Start:** Amazon Linux; **AMI:** Amazon Linux 2023 (x86_64)
  - **Instance type:** `t2.micro`
  - **Key pair (login):** `vockey`
  - **Network settings → Edit:** **VPC = Lab VPC**; **Subnet = Public Subnet**; **Auto-assign public IP = Enable**
  - **Firewall:** **Select existing security group**; **Common security groups = App-SG**. Do **not** leave *Create security group* selected.
  - **Configure storage:** retain the default settings (8 GiB gp3 in the tested session)
  - **Advanced details → IAM instance profile:** `Inventory-App-Role`
  - **Advanced details → User data:** paste the complete script below, preserving the URL as a single line.
  - **Summary:** verify correct AMI, `t2.micro`, `App-SG`, and storage; select **Launch instance**. Confirm the success message.

**EC2 user data — paste into the AWS Console's User data field (not a local terminal):**

```bash
#!/bin/bash
# Install Apache Web Server and PHP
dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel
dnf install -y mariadb105-server
# Download Lab files
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/06-lab-mod7-guided-VPC/s3/scripts/al2023-inventory-app.zip -O inventory-app.zip
unzip inventory-app.zip -d /var/www/html/
# Download and install the AWS SDK for PHP
wget https://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip
unzip aws.zip -d /var/www/html
# Turn on web server
systemctl enable httpd
systemctl start httpd
```

> **Console correction from tested attempt:** The EC2 launch screen initially selected the **default VPC** and **Create security group**. Both were corrected **before launch** to **Lab VPC / Public Subnet / App-SG**. Do not infer the correct network from the EC2 launch defaults.

### 7.2 Verify application — Steps 54–57

- [ ] **54.** Open the newly created instance from the launch-success page. **Copy its instance ID → paste after `EC2_INSTANCE_ID=` in Notepad.** Wait for **2/2 status checks passed**.
- [ ] **55.** Select **App Server**.
- [ ] **56.** In **Details**, **copy Public IPv4 DNS → paste after `EC2_PUBLIC_IPV4_DNS=` in Notepad.**
- [ ] **57.** Copy the hostname from `EC2_PUBLIC_IPV4_DNS=` in Notepad into a new browser tab (use `http://` if necessary). Verify the **Inventory** page appears with: **Please configure Settings to connect to database**. No database configuration is required for this VPC connectivity test.

> 📸 **NETC 3300 — SCREENSHOT 2 (AFTER STEP 57):** Capture the Inventory web page with the expected **“Please configure Settings to connect to database”** message. Save the image for your separate college Word submission.

> **If the application does not appear:** Wait 60 seconds and refresh; EC2 boot and user-data installation can take several minutes. Check that the instance has a public IPv4 DNS, App-SG permits HTTP/80, the public route table has `0.0.0.0/0 → Lab IGW`, and Public Subnet is associated with that route table. Investigate before recreating resources.

## 8. Submit, review, and end lab — Original Steps 58–61

- [ ] **58.** In AWS Academy, select **Submit**; confirm **Yes**.
- [ ] **59.** If results do not appear after a minute, select **Grades**. Resubmit after any corrections; the most recent submission is recorded.
- [ ] **60.** Open **Submission Report** and review each grader objective. In the tested session, all ten objectives passed: **50/50**.
- [ ] **61.** **Only after confirming the grade and saving required evidence**, select **End Lab → Yes**. Confirm the lab-ended message.

> **NETC 3300 college submission (separate from AWS Academy):** Place the two saved screenshots (after Steps **16** and **57**) in your own Word document, name it with your first name, last name, and assignment title, and upload it to the Canvas assignment by the stated due date. This is **not** the same as selecting AWS Academy **Submit**.
