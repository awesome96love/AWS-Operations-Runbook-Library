# AWS-VPC-002 — Creating a VPC Networking Environment for the Café

**AWS Academy Cloud Architecting · Module 7 Challenge Lab · NETC 3300 / ITNW 2475**  
**Workspace:** AWS Console + Windows PuTTY/Pageant · **Region:** use the lab's assigned Region (examples below assume `us-east-1`)  
**Prior validation:** Earlier runbook reports 56/56 on 2026-11-07. **This revision is source-reviewed, not yet rerun.**

> **Notepad — capture from THIS session** (copy values as you create resources):
> ```text
> BASTION_PUBLIC_IP=
> PRIVATE_INSTANCE_PRIVATE_IP=
> TEST_INSTANCE_PRIVATE_IP=
> ```
> Keep `.ppk` keys on your computer, **never in GitHub**. Copy Notepad values into the commands below when needed.

## Task 1 — Public networking (original Steps 1–7)

- [ ] **1–3 · AWS Academy:** Start Lab → wait for green status → **AWS** to open Console. Arrange guide and console side by side.
- [ ] **4 · VPC → Your VPCs:** Select the **pre-created `Lab VPC`**. Confirm its IPv4 CIDR is `10.0.0.0/16`; **do not create a second VPC**.
- [ ] **5 · VPC → Subnets → Create subnet:** VPC `Lab VPC`; name `Public Subnet`; AZ **a** in the assigned Region (e.g., `us-east-1a`); CIDR:
  ```text
  10.0.0.0/24
  ```
- [ ] **6 · VPC → Internet gateways:** Create an internet gateway (suggested name `Lab IGW`); **attach to `Lab VPC`**.
- [ ] **7 · VPC → Route tables:** Select the route table associated with `Public Subnet` (typically the VPC's main route table) → **Routes → Edit routes**. Add/edit:
  ```text
  Destination: 0.0.0.0/0
  Target:      your Internet Gateway
  ```
  **Check:** `10.0.0.0/16 → local` and `0.0.0.0/0 → igw-...` are Active. Verify `Public Subnet` uses this table. Don't add a duplicate default route.

## Task 2 — Bastion Host (Step 8)

- [ ] **EC2 → Instances → Launch instances:**
  ```text
  Name:       Bastion Host
  AMI:        Amazon Linux 2023
  Type:       t2.micro
  Key pair:   vockey
  VPC:        Lab VPC
  Subnet:     Public Subnet
  Public IP:  Enable
  Security group: Bastion Host SG (new)
  Inbound:    SSH | TCP 22 | My IP
  ```
- [ ] **Check the source before launching:** For an IPv4 SSH connection, `My IP` must show your **current public IPv4 `/32`**, not an IPv6 `/128` or `0.0.0.0/0`. Keep only the intended SSH inbound rule. Launch.
- [ ] When Running and status checks pass, **copy the Bastion Host's Public IPv4** into Notepad as `BASTION_PUBLIC_IP`.

## Task 3 — Test Bastion SSH (Steps 9–13)

- [ ] **9–11 · AWS Academy → AWS Details → Download PPK → Close.** Note the **actual downloaded filename** (the guide inconsistently calls it `labuser`/`labsuser`; use your real file).
- [ ] **12 · PuTTY:** Host `ec2-user@<BASTION_PUBLIC_IP>`; port `22`; Connection → SSH → Auth → Credentials → browse to the **downloaded Bastion `.ppk`**. Open and accept host key prompt if expected.
- [ ] **13 · Check:** Amazon Linux shell prompt appears. Close this *test* session when finished; later you will reconnect with agent forwarding.
  - **Timeout?** Check public IPv4, instance state, SSH source IPv4 `/32`, port 22, IGW route.
  - **Permission denied?** Confirm `ec2-user` and the **AWS Details downloaded** PPK, not `vockey2`.

## Task 4 — Private subnet (Step 14)

- [ ] **VPC → Subnets → Create subnet:** VPC `Lab VPC`; name `Private Subnet`; **same AZ** as public; CIDR:
  ```text
  10.0.1.0/24
  ```
  **Check:** This subnet will use the private route table in Task 5. Do not enable public IPv4 assignment for its EC2 instance.

## Task 5 — NAT and private routing (Steps 15–17)

- [ ] **15 · VPC → NAT gateways → Create NAT gateway:** name `Lab NAT Gateway`; **Public Subnet**; **Public** connectivity; **Allocate Elastic IP**; create. Wait for **Available**.
- [ ] **16 · VPC → Route tables → Create route table:** name `Private Route Table`; VPC `Lab VPC` → Create. **Subnet associations → Edit subnet associations → select `Private Subnet` → Save.**
- [ ] **SCREENSHOT — Step 16 (NETC 3300):** Capture `Private Route Table`, its VPC, and `Private Subnet` explicit association. Follow your instructor's specific screenshot framing if different.
- [ ] **17 · Private Route Table → Routes → Edit routes:** Add:
  ```text
  Destination: 0.0.0.0/0
  Target:      Lab NAT Gateway
  ```
  **Check:** private table → NAT; public table → Internet Gateway. `Private Subnet` is **not** associated with the public route table.

## Task 6 — Private Instance (Steps 18–19)

- [ ] **18 · EC2 → Key Pairs → Create key pair:** `vockey2`; download **`.ppk`** for PuTTY; keep locally.
- [ ] **19 · EC2 → Instances → Launch instances:**
  ```text
  Name:       Private Instance
  AMI:        Amazon Linux 2023
  Type:       t2.micro
  Key pair:   vockey2
  VPC:        Lab VPC
  Subnet:     Private Subnet
  Public IP:  Disable
  Security group: Private Instance SG (new)
  Inbound:    SSH | TCP 22 | source = Bastion Host SG
  ```
- [ ] Launch; verify Running, **private IPv4 assigned**, **no public IPv4**. Copy private IPv4 into Notepad as `PRIVATE_INSTANCE_PRIVATE_IP`.

## Task 7 — SSH passthrough (Windows Steps 20–30; Steps 31–35 are macOS/Linux alternative)

- [ ] **20–25 · Pageant:** Install/open Pageant if needed → **Add Key** twice: (1) `vockey2.ppk` and (2) the **AWS Details Bastion `.ppk`** downloaded in Task 3. **Verify two keys loaded.** Do not confuse the Bastion key with `vockey2`.
- [ ] **26–30 · NEW PuTTY session:** Connection → SSH → Auth → **Allow agent forwarding** (enable Pageant authentication if offered). Under Auth → Credentials, you may select the **Bastion `.ppk`** as the guide directs; Pageant still holds both keys. Connect to `ec2-user@<BASTION_PUBLIC_IP>` and accept expected host-key prompt.
  - **Check:** Bastion shell prompt appears. If key authentication fails, verify both keys in Pageant and that you selected the Bastion key for the initial hop.
- [ ] **31–35 · macOS/Linux only:** Skip on Windows. The original guide provides `ssh-agent`, `ssh-add`, and `ssh -A` instructions for those platforms.

## Task 8 — Verify private access and internet (Steps 36–38)

- [ ] **36 · From your computer:** Connect to Bastion with PuTTY and agent forwarding (Task 7).
- [ ] **37 · In the BASTION terminal:** Replace placeholder with Notepad value, then run:
  ```bash
  ssh ec2-user@<PRIVATE_INSTANCE_PRIVATE_IP>
  ```
  **Check:** Prompt changes to the Private Instance's hostname (`ip-10-0-1-...`). If it fails, check Pageant forwarding and `Private Instance SG` source.
- [ ] **38 · In the PRIVATE INSTANCE terminal:**
  ```bash
  ping 8.8.8.8
  ```
  **Check:** Replies received. Stop with **Ctrl+C**. This checks outbound reachability, not actual software downloads.

## Task 9 — Custom network ACL (Steps 39–41)

- [ ] **39 · VPC → Network ACLs:** Inspect the VPC default ACL (default rules allow traffic). Note that a custom ACL starts with deny-all rules.
- [ ] **40 · Create network ACL:** name `Lab Network ACL`; VPC `Lab VPC`.
- [ ] **41 · Lab Network ACL:** Add **Inbound** rule `100` → All traffic → source `0.0.0.0/0` → **ALLOW**. Add **Outbound** rule `100` → All traffic → destination `0.0.0.0/0` → **ALLOW**. Retain `*` DENY in both directions. **Subnet associations → Edit → Private Subnet → Save.**
  **Check:** `Private Subnet` associated; rule 100 allows traffic both directions before adding the targeted deny.

## Task 10 — Test and deny ICMP (Steps 42–44)

- [ ] **42 · EC2 → Launch instances:**
  ```text
  Name:       Test Instance
  AMI:        Amazon Linux 2023
  Type:       t2.micro
  Key pair:   vockey
  VPC:        Lab VPC
  Subnet:     Public Subnet
  Public IP:  Enable
  Security group: Test SG (new)
  Inbound:    All ICMP – IPv4 | default source per lab
  ```
  The guide says leave other values at default; **do not broaden source beyond what the lab requires**. Copy **Test Instance private IPv4** into Notepad as `TEST_INSTANCE_PRIVATE_IP`.
- [ ] **43 · In the PRIVATE INSTANCE terminal (not Bastion):** Replace placeholder and run:
  ```bash
  ping <TEST_INSTANCE_PRIVATE_IP>
  ```
  **Check:** Replies appear. **LEAVE PING RUNNING** and keep PuTTY open; switch to AWS Console for Step 44.
- [ ] **44 · VPC → Network ACLs → Lab Network ACL → Outbound rules → Edit:** Add rule:
  ```text
  Rule number: 50
  Type:        All ICMP – IPv4
  Destination: <TEST_INSTANCE_PRIVATE_IP>/32
  Action:      DENY
  ```
  Keep existing `100 ALLOW All traffic` and `* DENY`. Save. **Rule 50 must be evaluated before 100.**
- [ ] **SCREENSHOT — Step 44 (NETC 3300):** Capture outbound rules showing `50 DENY` to the Test Instance's `/32` and `100 ALLOW`.
- [ ] **Return to the still-running ping in the PRIVATE INSTANCE terminal.** Replies should stop after the ACL update. Wait for several requests, then **Ctrl+C**. **Check:** Before = replies; after = no replies. If replies continue, check correct ACL association, source terminal, destination IP, rule direction and priority.

## Questions, grading and completion (Steps 45–51)

- [ ] **45–47 · AWS Details → Access multiple choice questions:** Answer all six questions using your observed architecture. Pay attention to **stateful security-group return traffic** versus stateless NACL rules; don't rely on unverified option numbers from an older run.
- [ ] **48 · Submit → Yes. 49 · Grades** if results don't appear. **50 · Submission Report:** Review any missed objectives and correct only what evidence supports; resubmit if needed.
- [ ] **NETC 3300 college submission:** Ensure Step 16 and Step 44 screenshots are saved in the required document. This is separate from AWS Academy **Submit**.
- [ ] **51 · End Lab → Yes**, only after screenshots, grading, and any required submission evidence are complete.

> **Validation:** Original AWS Academy tasks 1–10 and steps 1–51 reviewed against supplied lab guide; Windows execution path detailed, macOS/Linux alternative referenced. Current-console labels should be confirmed during the next live attempt. Previous 56/56 result belongs to an earlier attempt; this revised runbook has **not** yet been rerun or grader-verified.
