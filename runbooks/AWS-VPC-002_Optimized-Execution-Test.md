# AWS-VPC-002 — Café VPC | Optimized Execution Test

**Purpose:** Retest the original AWS Academy *Challenge Lab: Creating a VPC Networking Environment for the Café* with fewer console switches. **Only execution order changes.** This is an experimental sequence, not yet AWS-tested. **Do not submit or grade this attempt.** End the lab after verifying the architecture and connectivity tests.

**Source:** Original AWS Academy lab, numbered steps 1–51. **Region:** Use the lab's assigned region (previous sessions used `us-east-1`). **Environment:** Windows + PuTTY/Pageant. The original guide's Windows SSH instructions apply; macOS/Linux steps 31–35 are an alternative, not additional required actions.

> **Notepad — capture current-session values:** `BASTION_PUBLIC_IP=`, `PRIVATE_INSTANCE_PRIVATE_IP=`, `TEST_INSTANCE_PRIVATE_IP=`, `MY_IPV4_CIDR=`, `NAT_GATEWAY_ID=`. Never reuse IPs or IDs from previous sessions. Keep `.ppk` files private; never upload them to EC2 or commit them to GitHub.

## 1 — Start and create both subnets (original steps 1–5, 14)

- [ ] 1–3 — Start Lab, wait for green indicator, open AWS Console, arrange instructions alongside console.
- [ ] 4 — VPC → Your VPCs: verify **Lab VPC** already exists. Do **not** create a second VPC.
- [ ] 5 — VPC → Subnets → Create subnet: create **Public Subnet** in **Lab VPC**.

  1. Availability Zone: **a** in assigned region (e.g., `us-east-1a`).
  2. IPv4 CIDR: `10.0.0.0/24`.

- [ ] 14 — Create **Private Subnet** in **Lab VPC**.

  1. Availability Zone: **same AZ** as Public Subnet.
  2. IPv4 CIDR: `10.0.1.0/24`.

**Check:** Both subnets exist in Lab VPC, with the intended CIDRs and matching AZs.

## 2 — Configure internet and private routing (original steps 6–7, 15–17)

- [ ] 6 — VPC → Internet gateways: create an internet gateway and **attach it to Lab VPC**.
- [ ] 7 — VPC → Route tables: identify the existing route table for **Lab VPC** that the Public Subnet uses. Add route:

  ```text
  Destination: 0.0.0.0/0
  Target:      Internet gateway created above
  ```

  **Check:** Public Subnet is associated with a route table containing the active internet-gateway route. Do not edit another VPC's route table.

- [ ] 15 — VPC → NAT gateways: create **Lab NAT Gateway**.

  ```text
  Subnet:      Public Subnet
  Elastic IP:  Allocate Elastic IP
  ```

  Record NAT gateway ID. While it provisions, continue with the next independent actions; verify **Available** before internet testing.

- [ ] 16 — VPC → Route tables: create **Private Route Table** in **Lab VPC**.
- [ ] 17 — Configure the private route table and subnet association.

  1. **Routes → Edit routes:** add `0.0.0.0/0` → **NAT Gateway** → **Lab NAT Gateway**.
  2. **Subnet associations → Edit:** select **Private Subnet** → Save.
  3. Verify **Private Subnet** uses **Private Route Table**, not the public route table.

**Check:** Public subnet routes to internet gateway; private subnet routes to NAT gateway. The NAT gateway is in Public Subnet.

## 3 — Prepare security groups, key, and ACL (original steps 8, 18–19, 39–42)

> **Efficiency change:** Create security groups before instances, then select **existing security group** at EC2 launch. These are the same groups and inbound requirements specified by the original launch steps.

- [ ] 8a — EC2 → Security Groups: create **Bastion Host SG** in **Lab VPC**.

  1. Inbound: **SSH**, TCP `22`, source **My IP**.
  2. **Verify the actual source is your current public IPv4 `/32`**. If My IP fills an IPv6 address, replace it with your verified public IPv4 plus `/32`.
  3. Remove any duplicate or broad `0.0.0.0/0` SSH inbound rule.

  ```text
  Example format only: YOUR.PUBLIC.IP.ADDRESS/32
  ```

- [ ] 19a — Create **Private Instance SG** in **Lab VPC**.

  1. Inbound: **SSH**, TCP `22`, source type **Custom**.
  2. Source: **Bastion Host SG** (security group reference, **not** Bastion public IP).

- [ ] 42a — Create **Test SG** in **Lab VPC**.

  1. Inbound: **All ICMP – IPv4**.
  2. **Leave other values at their lab-specified defaults**, including the source. Do not broaden them beyond the original instructions.

- [ ] 18 — EC2 → Key pairs: create **vockey2**; download its **PPK** for Windows. Keep existing lab-provided **vockey** for Bastion/Test instances.
- [ ] 39 — VPC → Network ACLs: inspect **Lab VPC's default ACL**. Confirm it allows all inbound and outbound traffic and is initially associated with the subnets.
- [ ] 40 — Create **Lab Network ACL** in **Lab VPC**. Confirm new custom ACL begins with deny-all rules.
- [ ] 41 — Configure **Lab Network ACL** and associate it with **Private Subnet**.

  1. **Inbound rules:** add rule `100` → All traffic → `0.0.0.0/0` → **ALLOW**.
  2. **Outbound rules:** add rule `100` → All traffic → `0.0.0.0/0` → **ALLOW**.
  3. Retain default `*` **DENY** rules.
  4. **Subnet associations → Edit:** associate **Private Subnet** with **Lab Network ACL**.
  5. Confirm Public Subnet remains on its intended ACL.

**Check:** Three named security groups exist in Lab VPC; `vockey2.ppk` is saved locally; custom ACL allows all traffic in/out of Private Subnet pending the later ICMP test.

## 4 — Launch three EC2 instances consecutively (original steps 8, 19, 42)

> Before clicking **Launch instance**, check **VPC, subnet, public IPv4, key pair, and existing security group**. This avoids the prior IPv6 SSH-rule and wrong-subnet problems.

- [ ] 8b — EC2 → Instances → Launch instances: **Bastion Host**.

  ```text
  Name:              Bastion Host
  AMI:               Amazon Linux 2023
  Instance type:     t2.micro
  Key pair:          vockey
  VPC:               Lab VPC
  Subnet:            Public Subnet
  Auto-assign IP:    Enable (public IPv4)
  Security group:    Select existing Bastion Host SG
  ```

  Wait for **Running** and status checks; capture `BASTION_PUBLIC_IP`.

- [ ] 19b — Launch **Private Instance**.

  ```text
  Name:              Private Instance
  AMI:               Amazon Linux 2023
  Instance type:     t2.micro
  Key pair:          vockey2
  VPC:               Lab VPC
  Subnet:            Private Subnet
  Security group:    Select existing Private Instance SG
  ```

  Do not enable a public IP for this private resource. Capture `PRIVATE_INSTANCE_PRIVATE_IP`.

- [ ] 42b — Launch **Test Instance**.

  ```text
  Name:              Test Instance
  AMI:               Amazon Linux 2023
  Instance type:     t2.micro
  Key pair:          vockey
  VPC:               Lab VPC
  Subnet:            Public Subnet
  Auto-assign IP:    Enable (public IPv4)
  Security group:    Select existing Test SG
  ```

  Capture `TEST_INSTANCE_PRIVATE_IP`.

**Check:** Three EC2 instances are running in the correct subnets; NAT gateway is **Available** before the internet test.

## 5 — SSH setup and connectivity (original steps 9–13, 20–30, 36–38)

- [ ] 9–11 — AWS Details → **Download PPK** (`labuser.ppk`); close AWS Details. This is the lab-provided key for Bastion/Test access.
- [ ] 12–13 — Test SSH access to **Bastion Host** with PuTTY using `ec2-user@BASTION_PUBLIC_IP` and `labuser.ppk`; close this initial test session as directed.

  **Check:** Amazon Linux prompt appears. If SSH times out, check Bastion's current public IPv4, SG IPv4 `/32`, and public subnet internet route before retrying.

- [ ] 20–25 — Start **Pageant**; add **both** `vockey2.ppk` and `labuser.ppk`. Confirm two keys are listed. (The source guide inconsistently calls the latter `labsuser.ppk`.)
- [ ] 26–30 — In PuTTY, configure SSH agent forwarding:

  1. **Connection → SSH → Auth:** enable **Allow agent forwarding** (location may differ by PuTTY version).
  2. **Auth → Credentials:** select the lab-provided `labuser.ppk` as the private key file, as directed by the guide.
  3. Open a **new** PuTTY connection to `ec2-user@BASTION_PUBLIC_IP` and accept the host-key prompt after verifying the intended host.
  4. **Never copy `.ppk` files onto the Bastion Host.**

- [ ] 36–37 — In the **Bastion Host terminal**, connect to the Private Instance using its **private** IP:

  ```bash
  ssh ec2-user@PRIVATE_INSTANCE_PRIVATE_IP
  ```

  Replace `PRIVATE_INSTANCE_PRIVATE_IP` with your current-session value. **Check:** Shell prompt now identifies the **Private Instance**, not Bastion.

- [ ] 38 — In the **Private Instance terminal**, test outbound internet connectivity:

  ```bash
  ping 8.8.8.8
  ```

  Confirm replies; press **Ctrl+C** to stop. If it fails, inspect private route table/NAT availability and the ACL association; do not create duplicate resources.

## 6 — Test and block ICMP (original steps 43–44)

- [ ] 43 — Stay in the **Private Instance terminal**. Start pinging the Test Instance's **private** IP:

  ```bash
  ping TEST_INSTANCE_PRIVATE_IP
  ```

  Replace placeholder with current-session value. **Verify replies first and leave ping running.** If no replies, check Test SG, correct IP, and both subnets' ACLs before adding a deny rule.

- [ ] 44 — In AWS Console → VPC → Network ACLs, select **Lab Network ACL** associated with **Private Subnet** (**not** the default/public-subnet ACL).

  1. **Outbound rules → Edit outbound rules.**
  2. Add rule **50** → **All ICMP – IPv4** → destination `TEST_INSTANCE_PRIVATE_IP/32` → **DENY**.
  3. Keep rule **100** All traffic → `0.0.0.0/0` → ALLOW and `*` DENY.
  4. Save; rule `50` must evaluate before rule `100`.
  5. Return to the **Private Instance terminal** and verify new ping replies **stop** (timeouts/no replies). Then press **Ctrl+C**.

  **Check:** You observed successful ICMP replies **before** the deny rule and blocked traffic **after** it. The deny is for the **Test Instance's private IPv4 `/32`**, not your home IP.

## 7 — Close experimental session (original steps 45–51)

- [ ] 45–50 — **Not performed in this experiment:** multiple-choice questions, AWS Academy Submit, Grades, and Submission Report. These are part of the original graded lab but intentionally excluded from this unsubmitted test. No college screenshots required for this attempt.
- [ ] Verify completed objectives: VPC/subnets/routing, NAT access, Bastion → Private SSH, private internet ping, Test Instance ping before/after ACL deny.
- [ ] 51 — AWS Academy lab page → **End Lab** → **Yes**. Confirm **Ended AWS Lab Successfully**.

## Retest notes (fill in only after execution)

- **Sequence actually tested:** Not yet tested.
- **Blocked or reordered dependencies:**
- **Console navigation changes observed:**
- **Original numbered steps audited:** 1–44 and 51 covered; 45–50 deliberately excluded from execution, as noted above.
- **Validation level:** Source-reviewed; not yet executed or grader-verified in this new sequence.
