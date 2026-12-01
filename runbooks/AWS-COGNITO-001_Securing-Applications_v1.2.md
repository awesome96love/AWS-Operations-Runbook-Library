# AWS-COGNITO-001 | Securing Applications with Amazon Cognito

**Guided execution checklist · Amazon Cognito · Birds web application**

| Field | Value |
|---|---|
| Status | **v1.2 — documentation reviewed; fresh execution pending** |
| Source | AWS Academy Guided Lab: Securing Applications by Using Amazon Cognito (98 numbered steps) |
| Environment | AWS Academy lab, Cloud9 terminal, AWS Console, Birds Node.js application |
| Services | Cognito user pools/identity pools, Cloud9, S3, CloudFront, IAM, DynamoDB |
| Estimated time | 60 minutes (lab estimate) |
| Date tested | **Not yet validated end-to-end**; Nov 12 retest blocked at Step 7 |

> [!IMPORTANT]
> **How to use:** Tick an action only after it succeeds. **Copy commands from their code blocks**, replace indicated placeholders, and verify the result before moving on. The original lab's step numbers are retained throughout. **Cloud9 Bash** = terminal; **Cloud9 Editor** = open source file; **Console left navigation** = menu; **Console main panel** = page content.
>
> **Fresh-session rule:** Never reuse resource IDs from a previous AWS Academy session. Do not commit temporary notes, passwords, or credentials. The lab-specified sample passwords below are only for this isolated exercise.
>
> **Console note:** AWS labels and screen layout can change. If a setting is absent, stop and inspect rather than guessing. Leave the `npm start` terminal running until instructed to stop it.

### Quick navigation

- [Prepare environment](#1--prepare-the-birds-application--steps-417) · [Review website](#2--review-unauthenticated-behavior--steps-1823) · [Configure user pool](#3--create-and-configure-the-cognito-user-pool--steps-2427)
- [Create users](#4--create-users-and-administrator-group--steps-2843) · [Connect user pool](#5--integrate-user-pool-into-application--steps-4456) · [Test login](#6--test-authentication-and-group-based-access--steps-5766)
- [Identity pool](#7--configure-existing-cognito-identity-pool--steps-6777) · [Connect identity pool](#8--integrate-identity-pool-into-application--steps-7888) · [Verify credentials](#9--test-temporary-aws-credentials--steps-8994) · [Submit](#10--submit-and-close-lab--steps-9598)

**Legend:** ☑ **Do** = checkable action · 🔎 **Verify** = expected result · ⚠️ **Watch out** = prevent a known failure.


## 0. Access the lab — Steps 1–3
- [ ] **1.** Select **Start Lab**; wait for the AWS status indicator to turn green. You can extend time with Start Lab before expiry.
- [ ] **2.** Select the **AWS** link to open the AWS Management Console; allow pop-ups if blocked.
- [ ] **3.** Arrange the Console and instructions/runbook side by side.

## 1. Prepare the Birds application — Steps 4–17
- [ ] **4.** In lab instructions select **AWS Details**.
- [ ] **5.** Open **Cloud9url** in a new tab.
- [ ] **6.** On your **local computer**, open Notepad (not Cloud9). Copy this entire template into a new file. Keep it open for the whole lab; enter values as you obtain them.

```text
AWS-COGNITO-001 — CURRENT LAB SESSION
S3 bucket:
CloudFront distribution domain:
User pool ID:
App client ID:
Amazon Cognito domain prefix:
Identity pool ID:
```

> ⚠️ **Watch out:** These values are *session-specific*. Do not copy sample values from this runbook or from yesterday's lab.
- [ ] **7.** In **Cloud9 → bottom panel → Bash terminal** (prompt ending `$`), run this **single copyable block**. It uses the exact ZIP URL printed in the supplied AWS Academy PDF. `&&` stops the sequence if the download or extraction fails.

```bash
cd /home/ec2-user/environment && \
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/10-lab-mod9-guided-Cognito/code.zip && \
unzip code.zip && \
cd resources && \
. ./setup.sh
```

> 🔎 **Verify:** The setup finishes and prints **The S3 bucket name is:** and **The CloudFront distribution domain is:**. Do **not** proceed on an error, even if the terminal returns to `$`.
>
> ⚠️ **Known external blocker (Nov 12, 2026):** The lab-provided S3 URL returned `404 Not Found` and `x-amz-delete-marker: true`. That means the ZIP was unavailable at the source URL during the test; it is **not** fixed by clearing cookies or restarting Cloud9. If this recurs, stop and report the URL and error to your instructor. Do not run `unzip` or `setup.sh` without the downloaded file. Availability may change.

- [ ] **8.** **CLOUD9 BASH:** At the end of setup output, find `The S3 bucket name is:` and `The CloudFront distribution domain is:`. Copy the exact values (not the example values) and record the **S3 bucket** and **CloudFront distribution domain** in Notepad.
- [ ] **9.** In **CLOUD9 EXPLORER (left file tree)**, expand `website/scripts`.
- [ ] **10.** In **CLOUD9 EDITOR**, open `config.js` (not the Bash terminal).
- [ ] **11.** In the **config.js editor**, replace `<cloudfront-domain>` in `CONFIG.BASE_NODE_SERVER_STR` with the **full** distribution domain, retaining `https://`.

```javascript
CONFIG.BASE_NODE_SERVER_STR = "https://YOUR_DISTRIBUTION.cloudfront.net";
```

- [ ] **12.** In **CLOUD9 EDITOR**, save `config.js` with **Ctrl+S**.
- [ ] **13.** Close the `config.js` editor tab using its **X**; leave Cloud9 open.
- [ ] **14.** In **Cloud9 Bash**, run the block below. When prompted, paste the **S3 bucket name from Step 8** and press Enter. The `head-bucket` check must succeed before the upload starts. **Do not paste this block into `config.js`.**

```bash
read -r -p 'Paste current S3 bucket name: ' S3_BUCKET
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

> 🔎 **Verify:** Look for `upload:` lines and **no** `NoSuchBucket` / `AccessDenied`. If the check fails, correct the bucket name; do not continue.

- [ ] **15.** Start the Node.js server in the **Cloud9 Linux shell** and **leave this terminal running**:

```bash
cd /home/ec2-user/environment/node_server
npm start
```

  > 🔎 **Verify:** `Live on port: 8080`.
- [ ] **16.** In AWS Console search, open **CloudFront**.
- [ ] **17.** Locate the lab distribution; wait until status is **Enabled** (the lab may display Deploying first).

> 🔎 **Verify before continuing:** Step 14 must show successful `upload:` lines and **no** `NoSuchBucket`, `AccessDenied`, or other AWS CLI errors. If `head-bucket` fails, **stop** and recheck the exact bucket name in Step 8; do not proceed merely because `$` returned. Node server must show `Live on port: 8080` and remain running. CloudFront distribution must be deployed/enabled.

## 2. Review unauthenticated behavior — Steps 18–23
- [ ] **18.** In a **browser address bar**, open `https://` followed by your **full CloudFront distribution domain** from Notepad (example format: `https://d123456.cloudfront.net`). Do not type the sample hostname.
- [ ] **19.** Open **BIRDS** and select a bird image; descriptions are public.
- [ ] **20.** Select **BACK** (scroll if needed).
- [ ] **21.** Select **SIGHTINGS**.
- [ ] **22.** Select **LOGIN**; confirm access-denied message and select **Dismiss**.
- [ ] **23.** Close the Birds tab; keep Cloud9 and the Node server running.

> 🔎 **Verify before continuing:** Public content works; protected login does not yet work.

## 3. Create and configure the Cognito user pool — Steps 24–27
- [ ] **24.** Open **Amazon Cognito** in AWS Console.
- [ ] **25.** In **Cognito LEFT NAV**, select **User pools**.
- [ ] **26.** In **MAIN PANEL**, select **Create user pool**.
- [ ] **27a.** In **MAIN PANEL → Set up your application**, choose **Traditional web application**; name `bird_app_client`; sign-in identifier **Username**; required sign-up attribute **email**.
- [ ] **27b.** In **MAIN PANEL**, for **Add a return URL**, enter `https://` + the **full current CloudFront distribution domain** + `/callback.html` (example format: `https://d123456.cloudfront.net/callback.html`). Select **Create user directory**.
- [ ] **27c.** Select **View login page**, inspect it, then close the tab.
- [ ] **27d.** Go to **Cognito LEFT NAV → User pools**; in **MAIN PANEL**, open the newly created pool. Select **Rename**, set `bird_app`, and **record User pool ID** in Notepad.
- [ ] **27e.** In **MAIN PANEL → Recommendations**, select app client `bird_app_client`; then open **Login pages → Edit** in the app client page.
- [ ] **27f.** In **Login pages edit panel**, confirm **Authorization code grant** and additionally select **Implicit grant**. Keep **Email** and **OpenID** scopes, clear **Phone**, then save. **Lab-only setting:** Implicit grant is prescribed by this training lab; for new production apps prefer authorization code with PKCE.
- [ ] **27g.** In **app client MAIN PANEL**, **record Client ID** (not client secret). Open the app client settings **Edit** control; under **Authentication flows**, select only `ALLOW_USER_PASSWORD_AUTH` (Console label may read **Sign in with username and password**) and clear all other flow checkboxes; save. **Lab-only setting:** This is not a recommended default for production.
- [ ] **27h.** In **Cognito LEFT NAV → Domain** (possibly under **Branding**), find the hosted Cognito domain. In Notepad, record **only the prefix before `.auth.us-east-1.amazoncognito.com`**. Example: `https://example.auth.us-east-1.amazoncognito.com` → `example`.

> 🔎 **Verify before continuing:** Pool `bird_app`, client `bird_app_client`, return URL and login settings saved; all three Cognito identifiers recorded.

## 4. Create users and administrator group — Steps 28–43
- [ ] **28.** In **Cognito LEFT NAV** for pool `bird_app`, select **Overview**.
- [ ] **29.** In **LEFT NAV → User management**, select **Users**.
- [ ] **30.** In **MAIN PANEL → Users**, select **Create user**.
- [ ] **31.** In **MAIN PANEL → Create user**, set username `testuser` and lab-provided password `Lab-password1$` (use any additional required fields shown in the Console).
- [ ] **32.** In **MAIN PANEL**, select **Create user** to finish `testuser`.
- [ ] **33.** Back in **MAIN PANEL → Users**, select **Create user** again. Enter `admin` and lab-provided password `Admin123$` (complete any additional required fields).
- [ ] **34.** In **MAIN PANEL**, select **Create user** to **finish creating `admin`**. This is the second user submission, not a third user. Verify `testuser` and `admin` appear in the Users list.
- [ ] **35.** In **Cognito LEFT NAV → User management**, select **Groups** (do not open an individual user).
- [ ] **36.** In **MAIN PANEL → Groups**, select **Create group**.
- [ ] **37.** In **MAIN PANEL**, enter group name `Administrators`.
- [ ] **38.** In **MAIN PANEL**, select **Create group** to save `Administrators`.
- [ ] **39.** In **MAIN PANEL → Groups list**, open `Administrators`.
- [ ] **40.** In **MAIN PANEL → group details**, select **Add user to group**.
- [ ] **41.** Select `admin`.
- [ ] **42.** Select **Add**.
- [ ] **43.** In **Cognito LEFT NAV**, return to **Overview**.

> 🔎 **Verify before continuing:** Both users exist; `admin` is a member of `Administrators`. The Console may request an email or temporary-password options not specified by the PDF; do not guess if blocked.

## 5. Integrate user pool into application — Steps 44–56
- [ ] **44.** Return to Cloud9.
- [ ] **45.** Stop Node server with **Ctrl+C** in its running terminal.
- [ ] **46.** Expand `website/scripts`.
- [ ] **47.** Open `config.js`.
- [ ] **48.** In **Cloud9 Editor → `website/scripts/config.js`**, find the four `CONFIG` lines below and **remove the leading `//` from each line**. Do not paste these assignments into Bash. Step 49 replaces the placeholders.

```javascript
//CONFIG.COGNITO_DOMAIN_STR = "<cognito-domain>";
//CONFIG.COGNITO_USER_POOL_ID_STR = "<cognito-user-pool-id>";
//CONFIG.COGNITO_USER_POOL_CLIENT_ID_STR = "<cognito-app-client-id>";
//CONFIG.CLOUDFRONT_DISTRO_STR = "<cloudfront-distribution>";
```

- [ ] **49.** Still in **Cloud9 Editor → `config.js`**, replace the four placeholder strings with **this session's Notepad values**. You may copy the four-line template below **into the same four positions**, then replace every `PASTE_...` value. Keep the variable name `CLOUDFRONT_DISTRO_STR` exactly as written in the source file.

```javascript
CONFIG.COGNITO_DOMAIN_STR = "PASTE_COGNITO_DOMAIN_PREFIX";
CONFIG.COGNITO_USER_POOL_ID_STR = "PASTE_USER_POOL_ID";
CONFIG.COGNITO_USER_POOL_CLIENT_ID_STR = "PASTE_APP_CLIENT_ID";
CONFIG.CLOUDFRONT_DISTRO_STR = "PASTE_CLOUDFRONT_PREFIX_ONLY";
```

  Example extraction: `https://abc.auth.us-east-1.amazoncognito.com` → `abc`; `d123.cloudfront.net` → `d123`. **Do not copy any IDs from a previous lab session.**
- [ ] **50.** Save `config.js`.
- [ ] **51.** In **Cloud9 Bash**, redeploy the website. This block **asks for the current bucket name** so it works even after opening a new terminal.

```bash
read -r -p 'Paste current S3 bucket name: ' S3_BUCKET
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

> 🔎 **Verify:** Successful `upload:` output, no S3 errors.

- [ ] **52.** Update server files in **Cloud9 Linux shell**:

```bash
cd /home/ec2-user/environment/node_server && \
cp package2.json package.json && \
cp libs/mw2.js libs/mw.js
```

- [ ] **53.** Expand `node_server` in Cloud9 Explorer.
- [ ] **54.** Open `package.json`.
- [ ] **55.** Replace `<cognito_user_pool_id>` in the `start` script with your recorded **user pool ID**, retaining the rest of the command, including `REGION_STR=us-east-1`.
- [ ] **56.** Save `package.json`.

> 🔎 **Verify before continuing:** Both client and server use the same **current-session user pool ID**; `CONFIG.COGNITO_DOMAIN_STR` and `CONFIG.CLOUDFRONT_DISTRO_STR` contain prefixes only; upload shows `upload:` lines with no errors; Node server stopped pending restart.

## 6. Test authentication and group-based access — Steps 57–66
- [ ] **57.** In **Cloud9 Linux shell** (still in `node_server`), start and leave running:

```bash
npm start
```

- [ ] **58.** Reopen or return to Birds site and refresh.
- [ ] **59.** Select **SIGHTINGS**; sightings should be gated by authentication.
- [ ] **60.** Select **LOGIN**.
- [ ] **61.** Sign in as `testuser` using the lab password; complete password change if prompted.
- [ ] **62.** Verify bird sightings list appears; if redirected Home, reopen **SIGHTINGS**.
- [ ] **63.** Select **SITEADMIN**; expect administrator-credentials warning; dismiss if shown.
- [ ] **64.** Select **ADMIN LOGIN**.
- [ ] **65.** Select **Sign in as a different user?**
- [ ] **66.** Sign in as `admin` using the lab password; change password if prompted; revisit **SITEADMIN** and verify **Admin page under construction**.

> 🔎 **Verify before continuing:** Ordinary user can access sightings but not admin page; `admin` can access admin page. If a JWT error occurs, the PDF recommends opening a new browser tab/window.

## 7. Configure existing Cognito identity pool — Steps 67–77
- [ ] **67.** In **Cognito LEFT NAV**, select **Identity pools**.
- [ ] **68.** In **MAIN PANEL**, open existing `bird_app_id_pool` (**do not create another pool**).
- [ ] **69.** Record **Identity pool ID** in Notepad.
- [ ] **70.** In **MAIN PANEL**, open **User access** tab.
- [ ] **71.** In **MAIN PANEL**, select **Add identity provider**.
- [ ] **72.** Select **Amazon Cognito user pool**.
- [ ] **73.** Choose user pool `bird_app`.
- [ ] **74.** Choose app client `bird_app_client`.
- [ ] **75.** Verify **Default authenticated role** in Role settings.
- [ ] **76.** Save changes.
- [ ] **77.** Review **Authenticated access**; verify default authenticated IAM role is configured.

> 🔎 **Verify before continuing:** Existing identity pool trusts the newly created user pool/client; authenticated IAM role is assigned.

## 8. Integrate identity pool into application — Steps 78–88
- [ ] **78.** Return to Cloud9.
- [ ] **79.** Stop running Node server with **Ctrl+C**.
- [ ] **80.** Expand `website/scripts`.
- [ ] **81.** Open `config.js`.
- [ ] **82.** In **CLOUD9 EDITOR**, uncomment the final `CONFIG.COGNITO_IDENTITY_POOL_ID_STR` line and replace its placeholder with the **identity pool ID** (not user pool ID).
- [ ] **83.** Save `config.js`.
- [ ] **84.** Open `website/scripts/auth.js`.
- [ ] **85.** In **Cloud9 Editor → `website/scripts/auth.js`**, find the `Logins` provider key near line 91. **Replace only `<cognito-user-pool-id>`** with the current **User pool ID** from Notepad. Leave the surrounding `AWS.CognitoIdentityCredentials` code and `token_str_or_null` untouched. The line should have this structure:

```javascript
"cognito-idp.us-east-1.amazonaws.com/PASTE_USER_POOL_ID": token_str_or_null
```

> ⚠️ **Watch out:** This is the **user pool ID**, not the **identity pool ID**. Do not paste the example line into Bash.

- [ ] **86.** Save `auth.js`.
- [ ] **87.** In **Cloud9 Bash**, upload the updated website. Paste the **current session's** bucket name at the prompt.

```bash
read -r -p 'Paste current S3 bucket name: ' S3_BUCKET
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

> 🔎 **Verify:** Successful `upload:` output and no S3 errors.

- [ ] **88.** Ensure Node server is running; if stopped, in **Cloud9 Linux shell**:

```bash
cd /home/ec2-user/environment/node_server
npm start
```

> 🔎 **Verify before continuing:** `config.js` contains **current-session** identity pool ID; `auth.js` provider key contains **current-session** user pool ID; upload has no errors; server running.

## 9. Test temporary AWS credentials — Steps 89–94
- [ ] **89.** Return to Birds site.
- [ ] **90.** Select **HOME** and refresh to load updated code.
- [ ] **91.** Select **REPORT**.
- [ ] **92.** Select **LOGIN** and sign in as `admin` if not already signed in.
- [ ] **93.** Select **REPORT** again if necessary.
- [ ] **94.** Select **VALIDATE MY TEMPORARY AWS CREDENTIALS**. Expected lab result: connection to DynamoDB table `BirdSightings` and **0 rows** (for the initial lab state).

> 🔎 **Verify before continuing:** Temporary AWS credentials are accepted and the app successfully queries DynamoDB. If row count differs, inspect actual data rather than assuming failure.

## 10. Submit and close lab — Steps 95–98
- [ ] **95.** Select **Submit** in AWS Academy.
- [ ] **96.** Confirm **Yes**; review **Grades** when available. Resubmit after corrections if needed.
- [ ] **97.** Open **Submission Report** for detailed feedback.
- [ ] **98.** Only after checking grade/feedback, select **End Lab → Yes**; confirm `Ended AWS Lab Successfully`.

**Final verification:** Record actual completion and score outside the public runbook; mark this document tested only after a successful execution.

---

## Execution safeguards
- **Fresh lab:** Do not reuse yesterday’s bucket, CloudFront domain, user pool ID, app client ID, or identity pool ID. Setup creates/provides values for the active session.
- **S3 errors:** `NoSuchBucket` means the upload failed even if the shell returns to `$`. Recheck the setup output and bucket variable before trying again.
- **Editor vs terminal:** `CONFIG.* = ...` and `package.json` scripts are file contents; run only `wget`, `unzip`, `cd`, `aws`, `cp`, and `npm` in Bash.
- **Lab-specific security:** The lab requests implicit OAuth grant and username/password authentication. Follow only in the isolated Academy lab; do not treat them as production defaults.

## Maintenance notes — documentation only, not execution steps
- [ ] Verify whether Cognito **Login pages**, **Domain**, and **Authentication flows** match current Console layout (PDF step 27).
- [ ] Verify user creation requirements (email/temporary password) absent from PDF (steps 31–34).
- [ ] Review whether dual OAuth grants and `ALLOW_USER_PASSWORD_AUTH` are necessary for this legacy sample; do not silently change lab settings.
- [ ] Check Cloud9 availability and pre-provisioned `bird_app_id_pool` in the lab account (steps 4–5, 67–68).
- [ ] Confirm whether NETC 3300 requires screenshots; this PDF specifies **no screenshot capture steps**.
- [ ] Record any GUI mismatches, failed commands, changed paths, and fixes during fresh execution for v1.2.
- [ ] Validate whether Cognito callback URL and flow settings are displayed in the same locations in the new session.
- [ ] Confirm Step 14 `head-bucket` check works under Academy IAM restrictions; if denied, check bucket in S3 Console and investigate rather than assuming the bucket is absent.


---

## Validation and revision record

| Item | Result |
|---|---|
| Source comparison | Steps **1–98** checked against the supplied AWS Academy lab PDF; Step 27's nested settings expanded into **27a–27h** |
| Copy/paste ergonomics | Step 6 contains its own Notepad template; Bash commands separated from JavaScript/file edits; S3 upload prompts for the bucket at each upload |
| Error prevention | Explicit success checks after setup, uploads, server start, user pool, identity pool, and app tests |
| Known source dependency | On **Nov 12, 2026**, Step 7's AWS Academy download URL returned S3 `404` with `x-amz-delete-marker: true` |
| Live execution | **NOT VERIFIED** for v1.2; do not mark successful until a complete new run |

**Portfolio hygiene:** Keep v1.1 unchanged for comparison. Save this file as v1.2, test it from a fresh session, and commit/push only when you are ready. Do not publish lab passwords or personal temporary identifiers in a public repository without reviewing your institution's sharing rules.
