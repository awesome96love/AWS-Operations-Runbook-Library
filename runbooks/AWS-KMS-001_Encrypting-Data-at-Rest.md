# AWS-KMS-001 — Encrypting Data at Rest Using AWS Encryption Options

> **Status:** First guided execution completed (25/25); Markdown-only retest pending  
> **Environment:** AWS Academy lab, `us-east-1` (N. Virginia)  
> **Primary service:** AWS KMS  
> **Related services:** Amazon S3, Amazon EC2, Amazon EBS, AWS CloudTrail  
> **Source:** *Guided Lab: Encrypting Data at Rest by Using AWS Encryption Options* (AWS Academy, 2023)  
> **Tested:** 2026-11-13 | **First run:** 44 minutes (2:30 → 1:46 remaining) | **Grade:** 25/25  
> **Validation:** Guided execution successful; this standalone Markdown version has **not yet** been independently retested.

## Purpose

Verify S3 default encryption; create a customer managed KMS key; encrypt and attach an EBS data volume; demonstrate that a disabled KMS key blocks reattachment; review CloudTrail activity; and enable annual key rotation.

## Before you begin

- Use **only the AWS Academy lab account** and its prescribed resources. Do not perform this procedure in a production account.
- Start the lab and wait for the green readiness indicator. Use the AWS link in the lab to open the console. Check that the region is **US East (N. Virginia), `us-east-1`**.
- Download the lab-provided **`clock.png`** from the original instructions before uploading it. The runbook does not contain the image file.
- Keep the original lab instructions available for grading and source references. This runbook preserves every original numbered step.
- **Security:** The lab explicitly requests public-read access to a test image. Do not use sensitive files or make other buckets public. If the lab account blocks public access, record the error rather than disabling account-wide protections.

### Execution values (fill in as you go)

| Field | Value |
|---|---|
| AWS region | `us-east-1` |
| S3 bucket (contains `imagebucket`) | `________________` |
| Image | `clock.png` |
| KMS alias | `MyKMSKey` |
| KMS key ID | `________________` |
| EC2 instance | `LabInstance` |
| EC2 Availability Zone | `________________` |
| New EBS volume ID | `________________` |
| **EBS device name** | `________________` (example: `/dev/sdf`) |
| KMS administrator / user role | `voclabs` |

**Device name rule:** In **Steps 41, 57–58, and 68–69**, enter the **same device name recorded in Step 41** (for example `/dev/sdf`) if the attach form requires one. The actual name may differ. Do not confuse the device name with the EBS volume ID.

## Start lab and open console — Steps 1–2

- [ ] **1.** In AWS Academy, select **Start Lab**. Wait for the status indicator to turn **green**. If needed, Start Lab can refresh the session before time expires.
- [ ] **2.** Select the **AWS** link to open the AWS Management Console. Allow the browser pop-up if blocked.

## Task 1 — Review S3 default encryption — Steps 3–18

- [ ] **3.** Download the lab-linked `clock.png` to your computer.
- [ ] **4.** AWS search → **S3**.
- [ ] **5.** Left navigation → **Buckets**.
- [ ] **6.** Open the bucket whose name contains `imagebucket`. Record its full name above.
- [ ] **7.** Open **Properties**. Under **Default encryption**, verify SSE-S3 is configured for new objects.
- [ ] **8.** Open the **Objects** tab.
- [ ] **9.** Select **Upload**.
- [ ] **10.** Select **Add files**.
- [ ] **11.** Select the downloaded `clock.png`.
- [ ] **12.** Expand **Permissions** on the upload page, if present.
- [ ] **13.** Select **Grant public-read access** as instructed by this lab, if available.
- [ ] **14.** Acknowledge the public-read warning. **Lab-only test object; never use sensitive content.**
- [ ] **15.** Select **Upload**.
- [ ] **16.** After success, select **Close**.
- [ ] **17.** Open the `clock.png` object details. Verify **Server-side encryption → SSE-S3**. **Do not edit encryption.** If you entered **Edit server-side encryption**, choose **Cancel** to return to object details.
- [ ] **18.** Under **Object overview**, open **Object URL**. Confirm the clock image opens. If **AccessDenied**, document the issue; do not weaken unrelated security controls.

**Check:** S3 stores the object encrypted at rest; S3 decrypts it transparently for authorized reads. Public access is a separate permissions setting.

## Task 2 — Create customer managed KMS key — Steps 19–30

- [ ] **19.** AWS search → **Key Management Service (KMS)**.
- [ ] **20.** Left navigation → **Customer managed keys**.
- [ ] **21.** Select **Create key**.
- [ ] **22.** Set **Key type: Symmetric**. Keep other lab-unspecified settings at defaults.
- [ ] **23.** Select **Next**.
- [ ] **24.** Under **Alias**, enter **`MyKMSKey`**.
- [ ] **25.** Select **Next**.
- [ ] **26.** Under **Key administrators**, search for and select the **`voclabs`** role.
- [ ] **27.** Select **Next**.
- [ ] **28.** Under **Key users**, search for and select **`voclabs`** again.
- [ ] **29.** Select **Next**. **2026 console addition:** On **Step 5 — Edit key policy (optional)**, **leave the policy unchanged and select Next**.
- [ ] **30.** On **Step 6 — Review**, verify alias, administrators, and key users; select **Finish**. Confirm `MyKMSKey` appears under Customer managed keys; record its key ID.

**Check:** Key alias `MyKMSKey`; key enabled; `voclabs` assigned as administrator and user. An old key in **Pending deletion** may appear after a prior attempt; do not select it.

## Task 3 — Create and attach encrypted EBS volume — Steps 31–45

- [ ] **31.** AWS search → **EC2**.
- [ ] **32.** Left navigation → **Instances**. Locate **LabInstance** and record its **Availability Zone** (may require selecting the instance).
- [ ] **33.** Open the **Instance ID** for **LabInstance**.
- [ ] **34.** Open **Storage**. Observe the existing **8 GiB root volume**, reported by this lab as **not encrypted**. **Do not modify it.**
- [ ] **35.** Left navigation → **Elastic Block Store → Volumes**.
- [ ] **36.** Select **Create volume**.
- [ ] **37.** Configure the new volume: **Volume type: default**; **Size: 1 GiB**; **Availability Zone: exactly the LabInstance AZ**; **Encrypt this volume: checked**; **KMS key: `MyKMSKey`**.
- [ ] **38.** Select **Create volume**. **Wait until the new volume state is `Available` before Step 39.**
- [ ] **39.** Open the **new 1 GiB volume ID**. Record the ID above.
- [ ] **40.** Select **Actions → Attach volume**.
- [ ] **41.** Choose **LabInstance**. In **Device name**, use the name suggested/required by AWS (for example **`/dev/sdf`**) and **record the exact value above**. You will need it again in **Steps 58 and 69**.
- [ ] **42.** Select **Attach volume**. Confirm attachment succeeds.
- [ ] **43.** Open EC2 **Instances** (in a new tab if convenient).
- [ ] **44.** Select **LabInstance**.
- [ ] **45.** Open **Storage** and verify **two volumes**: **8 GiB root (unencrypted in this lab)** and **1 GiB data volume (encrypted; KMS key ID shown)**. Refresh if necessary.

**Check:** Encrypted data volume attached; key ID corresponds to `MyKMSKey`.

## Task 4 — Disable KMS key, verify failure, restore access — Steps 46–69

> **Intentional failure test.** The first reattachment must fail while the key is disabled. Do **not** delete the key or force-detach the root volume. Restore the key and reattach the data volume before leaving this task.

- [ ] **46.** Open **KMS**.
- [ ] **47.** Open **Customer managed keys**.
- [ ] **48.** Select **`MyKMSKey` → Key actions → Disable**.
- [ ] **49.** Confirm the warning checkbox, then select **Disable key**. Verify status **Disabled**.
- [ ] **50.** Return to **EC2**.
- [ ] **51.** Open **Volumes**.
- [ ] **52.** Open the **new 1 GiB encrypted data volume**, using the ID recorded above (**not** the root volume).
- [ ] **53.** Select **Actions → Detach volume**.
- [ ] **54.** Confirm **Detach**. Wait for volume state **Available**.
- [ ] **55.** Refresh the Volumes page. **2026 UI:** the circular-arrow **Refresh** icon is **to the left of Recycle Bin**, not necessarily beside Actions. Confirm the data volume is **Available**.
- [ ] **56.** Select the same data volume → **Actions → Attach volume**.
- [ ] **57.** Choose **LabInstance**. For **Device name**, use the **same value recorded in Step 41** (example `/dev/sdf`).
- [ ] **58.** Select **Attach volume**. **Expected: failure** indicating the encrypted volume cannot access its disabled KMS key. Record the observed error; **do not troubleshoot this expected failure**.
- [ ] **59.** AWS search → **CloudTrail**.
- [ ] **60.** Left navigation → **Event history**.
- [ ] **61.** Open the **DisableKey** event. Verify **Event name `DisableKey`**, **Event source `kms.amazonaws.com`**, **Event time**, and **key ID** under **Resources referenced / Event record**.
- [ ] **62.** Return to **Event history**.
- [ ] **63.** Open **AttachVolume** for the failed attempt. Review its event details and failure. Use event time/volume ID to distinguish it from successful attaches.
- [ ] **64.** Return to **KMS**.
- [ ] **65.** Under **Customer managed keys**, select **`MyKMSKey` → Key actions → Enable**. Verify **Enabled**.
- [ ] **66.** Return to **EC2**.
- [ ] **67.** Open **Volumes**.
- [ ] **68.** Select the **same 1 GiB encrypted data volume** → **Actions → Attach volume**.
- [ ] **69.** Select **LabInstance**; if prompted for **Device name**, enter the **same Step 41 value** (example `/dev/sdf`); select **Attach volume**. **Expected: success**. Verify the volume is **In-use / attached**.

**Check:** Disabled key → attachment denied; re-enabled key → attachment succeeds. CloudTrail records the actions.

## Task 5 — Review KMS events in CloudTrail — Steps 70–76

> **Exploration task:** Keep it quick, but verify the named events rather than skipping the original steps. Events may take several minutes to appear.

- [ ] **70.** Open **CloudTrail**.
- [ ] **71.** Open **Event history** and locate the **Event source** column.
- [ ] **72.** Under **Lookup attributes**, change the selector from **Read-only** to **Event source**.
- [ ] **73.** Search for and select **`kms.amazonaws.com`**.
- [ ] **74.** Open **CreateGrant** and review its key, principal, and event details.
- [ ] **75.** Return to Event history; open a **Decrypt** event and review details. If absent, **wait a few minutes and refresh**.
- [ ] **76.** Review **GenerateDataKeyWithoutPlaintext**; optionally inspect **RetireGrant** if present.

**Check:** Event history provides recent API activity; these entries demonstrate KMS usage during EBS encryption and attachment.

## Task 6 — Enable automatic KMS key rotation — Steps 77–82

- [ ] **77.** Open **KMS**.
- [ ] **78.** Open **Customer managed keys**.
- [ ] **79.** Open **`MyKMSKey`**.
- [ ] **80.** **2026 UI:** Open **Key material and rotations** (the older instructions say **Key rotation**). Under **Automatic key rotation**, select **Edit**.
- [ ] **81.** On **Edit automatic key rotation**, select **Enable** and set **Rotation period (in days): `365`**. **Do not use the separate `Rotate now` button.**
- [ ] **82.** Select **Save**. Verify **Automatic key rotation: Enabled** and **Rotation period: 365 days**.

**Check:** Annual automatic rotation configured; actual key rotation occurs later, not during this lab.

## Submit and end lab — Steps 83–86

- [ ] **83.** In the AWS Academy lab instructions, select **Submit**.
- [ ] **84.** Select **Yes**; wait for **Grades** to appear. You can resubmit after corrections; the most recent submission is recorded.
- [ ] **85.** Open **Submission Report** and review the score and feedback.
- [ ] **86.** After verifying the submission, select **End Lab → Yes**. Confirm **Ended AWS Lab Successfully**.

## First-run evidence and console differences

| Original step(s) | First execution finding | Runbook resolution |
|---|---|---|
| 17 | Entered **Edit server-side encryption** rather than remaining on object details | Cancel edit; inspect SSE-S3 without saving changes |
| 29–30 | New **Edit key policy (optional)** page inserted before Review | Leave policy unchanged → Next → Review → Finish |
| 38–39 | New EBS volume needs time to become **Available** | Explicit wait before opening/attaching |
| 41, 57–58, 68–69 | Reattachment form requires device name | Record once at Step 41; repeat exact value at each attachment |
| 55 | Refresh icon moved | Use circular-arrow refresh near **Recycle Bin** |
| 61 | CloudTrail displays **Resources referenced** and JSON event record | Verify event name, source, time, and key ID |
| 70–76 | Exploratory steps can be completed efficiently | Compact checklist retaining each step and event |
| 80–82 | Rotation tab and controls changed | **Key material and rotations → Edit → Enable → 365 days → Save** |

## Troubleshooting quick reference

| Symptom | Action |
|---|---|
| `clock.png` URL returns AccessDenied | Check object-level permissions and lab restrictions; do not alter account-wide public access protections just to force a result |
| KMS key absent from selection | Verify `us-east-1`, correct alias, and key **Enabled** |
| Volume cannot attach to EC2 | Confirm **same Availability Zone** and volume state **Available** |
| Attach fails during Step 58 | **Expected** with disabled KMS key; continue to CloudTrail, then re-enable |
| Attach still fails at Step 69 | Confirm key **Enabled**, correct volume, matching AZ, and original device name; capture exact error |
| CloudTrail event missing | Confirm region, event filter, and time; allow several minutes for delivery |
| Rotation setting differs | Use **Automatic key rotation → Edit**, not **Rotate now** |

## Procedural quality audit

- [x] Original numbered steps **1–86** represented in order, including submission and cleanup.
- [x] Console changes documented from first-run screenshots and observations.
- [x] All attachment steps identify the instance, volume, and device-name dependency.
- [x] Expected KMS failure clearly separated from unexpected errors.
- [x] Key re-enabled and volume reattached before submission.
- [x] Task 5 shortened without omitting named events or step numbers.
- [x] No unnecessary key-policy edits, root-volume changes, or immediate key rotation.
- [x] First-run score and timing recorded.
- [ ] **Second-run validation:** Execute **only this Markdown** from a fresh lab session; log any unclear or missing instructions.

### Retest record

| Field | Second run |
|---|---|
| Date | |
| Start timer | |
| Finish timer | |
| Elapsed time | |
| Score | |
| Assistance required | |
| Corrections required | |

**Retest success criteria:** Complete all 86 steps in sequence, achieve 25/25, restore the encrypted volume after the intentional failure, and require no reference to the source PDF for procedural navigation (except retrieving the lab-provided image and using the Academy submission controls).
