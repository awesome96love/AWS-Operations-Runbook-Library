# AWS-COGNITO-001 | Securing Applications by Using Amazon Cognito

**AWS Academy guided lab · Birds application · execution checklist**

> **Source:** Original AWS Academy lab PDF (98 numbered steps). Every step 1–98 is retained; Step 27 is expanded into 27a–27h to match the newer Cognito console.
>
> **Fresh-session values:** Use only identifiers created or displayed in the current lab. **Never reuse the example values or the IDs from the Nov 14 attempt.**
>
> **Where commands go:** `bash` blocks → **Cloud9 terminal**. JavaScript and JSON snippets → **Cloud9 editor**. Keep the Node server running when testing.
>
> **Validation status:** Updated from the Nov 14, 2026 execution (**25/30**). The documented login workaround succeeded manually but **Task 5 failed grading**; a full 30/30 rerun has not been verified. The runbook must not imply otherwise.

**Markers:** ☑️ action · 🔎 expected result · ⚠️ known failure / caution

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

  **Required formats (verified against PDF Step 49):**
  - Cognito domain: **prefix only**, e.g. `example`, not `https://example.auth.us-east-1.amazoncognito.com`.
  - CloudFront distribution: **prefix only**, e.g. `d123456`, not `d123456.cloudfront.net`.
  - User pool ID: full `us-east-1_...` identifier.
  - App client ID: full client ID.
  - **Line `CONFIG.BASE_NODE_SERVER_STR` from Step 11 is different:** it MUST remain the full `https://d123456.cloudfront.net` URL.
  - **Do not copy any IDs from a previous lab session.**
- [ ] **50.** **Save `config.js` with Ctrl+S**. Confirm the unsaved-change dot disappears from the editor tab. Check all five values against the format notes above.
- [ ] **51.** In **Cloud9 Bash**, redeploy the website. This block **asks for the current bucket name** so it works even after opening a new terminal.

```bash
read -r -p 'Paste current S3 bucket name: ' S3_BUCKET
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

> 🔎 **Verify:** Successful `upload:` output, no S3 errors. **Confirm the S3 copy contains the saved prefixes** (not the older full domains): in Bash run `aws s3 cp "s3://${S3_BUCKET}/scripts/config.js" -` and inspect `COGNITO_DOMAIN_STR` and `CLOUDFRONT_DISTRO_STR`. If either includes a suffix, save `config.js` in the editor, re-upload, and verify again.

- [ ] **52.** Update server files in **Cloud9 Linux shell**:

```bash
cd /home/ec2-user/environment/node_server && \
cp package2.json package.json && \
cp libs/mw2.js libs/mw.js
```

- [ ] **53.** Expand `node_server` in Cloud9 Explorer.
- [ ] **54.** Open `package.json`.
- [ ] **55.** In `node_server/package.json`, replace `<cognito_user_pool_id>` in the `start` script with your recorded **user pool ID**. The final script must have this structure (do not paste the example ID literally):

```json
"start": "REGION_STR=us-east-1 USER_POOL_ID_STR=us-east-1_YOUR_USER_POOL_ID node index.js"
```

  Check JSON commas and quotation marks before saving.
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
- [ ] **61.** Sign in as `testuser` using the lab password; complete password change if prompted. The first sign-in may also ask for an email address.

> ⚠️ **Observed login issue (Nov 14):** After correcting and verifying both domain prefixes in S3, the Birds **LOGIN** button still opened Cognito's **“Login pages unavailable”** message, even though the URL and Cognito app-client settings appeared correct. **Workaround that succeeded for manual authentication:** Cognito console → user pool `bird_app` → **App clients** → `bird_app_client` → **Login pages** → **View login page**, then sign in and complete the first-login password change. The login redirected successfully to Birds. **However, the lab grader still awarded Task 5 (application integrated with user pool) 0/5**, so this is a manual-access workaround, **not a verified fix for the grading objective**. Do not change branding to Hosted UI (classic): this attempt was denied by Academy IAM (`AccessDeniedException`).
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
- [ ] **82.** In **CLOUD9 EDITOR**, uncomment the final `CONFIG.COGNITO_IDENTITY_POOL_ID_STR` line and replace its placeholder with the **identity pool ID** (with a colon, e.g. `us-east-1:...`), **not** the user pool ID (`us-east-1_...`).
- [ ] **83.** Save `config.js`.
- [ ] **84.** Open `website/scripts/auth.js`.
- [ ] **85.** In **Cloud9 Editor → `website/scripts/auth.js`**, find the `Logins` provider key near line 91. **Replace only `<cognito-user-pool-id>`** with the current **User pool ID** from Notepad. Leave the surrounding `AWS.CognitoIdentityCredentials` code and `token_str_or_null` untouched. The line should have this structure:

```javascript
"cognito-idp.us-east-1.amazonaws.com/PASTE_USER_POOL_ID": token_str_or_null
```

> ⚠️ **Watch out:** This is the **user pool ID**, not the **identity pool ID**. Do not paste the example line into Bash.

- [ ] **86.** **Save `auth.js` (Ctrl+S)** and confirm its tab has no unsaved-change dot. The Cloud9 editor may flag `CONFIG is not defined` because it is declared in `config.js`; this warning alone is not proof of a browser runtime failure. Do not rewrite working lab code solely to silence editor warnings.
- [ ] **87.** In **Cloud9 Bash**, upload the updated website. Paste the **current session's** bucket name at the prompt.

```bash
read -r -p 'Paste current S3 bucket name: ' S3_BUCKET
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

> 🔎 **Verify:** Successful `upload:` output and no S3 errors. **Step 87 runs from `/home/ec2-user/environment`**, not `node_server`; otherwise `website` cannot be found. To verify the saved upload, run `aws s3 cp "s3://${S3_BUCKET}/scripts/config.js" -` and `aws s3 cp "s3://${S3_BUCKET}/scripts/auth.js" -` (the second command may produce lengthy output; inspect the user pool ID near `Logins`). Do not paste or publish token output.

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
- [ ] **96.** Confirm **Yes**; review **Grades** when available. Resubmit after corrections if needed. **Observed Nov 14 score: 25/30; Task 5 = 0/5; Tasks 1–4 and 6 = 5/5.** Do not claim that a successful manual login guarantees Task 5 credit.
- [ ] **97.** Open **Submission Report** for detailed feedback.
- [ ] **98.** Only after checking grade/feedback, select **End Lab → Yes**; confirm `Ended AWS Lab Successfully`.

**Final verification:** Record actual completion and score outside the public runbook; mark this document tested only after a successful execution.

---

## Confirmed troubleshooting from Nov 14 attempt

- **Domain doubled in URL:** `COGNITO_DOMAIN_STR` and `CLOUDFRONT_DISTRO_STR` require **prefixes** (Step 49). `BASE_NODE_SERVER_STR` requires the **full URL** (Step 11).
- **Correct editor but wrong S3 file:** The editor changes were not saved before upload. **Ctrl+S → upload → read S3 file back** to verify.
- **`npm` issue:** Terminal command was mistyped as `nmp`. Use `npm start`; success text: `Live on port: 8080`.
- **S3 path error:** `aws s3 cp website ...` failed while the terminal was in `node_server`. Run `cd /home/ec2-user/environment` first.
- **Cognito login:** The app button produced “Login pages unavailable”; Cognito's **View login page** worked for manual sign-in. Classic branding change was blocked by IAM. **Grader Task 5 remained 0/5.**
- **Identity pool integration:** Use **identity pool ID** in `config.js` and **user pool ID** in the `auth.js` `Logins` key (Step 85); the successful grader score for Task 6 was 5/5.
- **Sensitive output:** The terminal may print JWTs after authentication. Do not include them in screenshots, notes, GitHub commits, or the runbook.

## Python automation decision

**Not included in this version.** Automatically inserting session IDs into source code or the Markdown checklist introduces another failure point. In this run, the biggest problems were **prefix-vs-URL formatting** and **unsaved changes**. The explicit copy-and-verify steps above address both without an untested generator. A future optional Python generator should be added only after its outputs are compared with the original PDF and tested against a fresh lab session.

