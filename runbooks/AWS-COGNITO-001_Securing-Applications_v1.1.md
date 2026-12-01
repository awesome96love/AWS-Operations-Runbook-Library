# AWS-COGNITO-001 — Securing Applications with Amazon Cognito

| Field | Value |
|---|---|
| Status | v1.1 revised — awaiting fresh execution validation |
| Source | AWS Academy Guided Lab: Securing Applications by Using Amazon Cognito (98 numbered steps) |
| Environment | AWS Academy lab, Cloud9 terminal, AWS Console, Birds Node.js application |
| Services | Cognito user pools/identity pools, Cloud9, S3, CloudFront, IAM, DynamoDB |
| Estimated time | 60 minutes (lab estimate) |
| Date tested | Not yet validated end-to-end |

> **Before starting:** Open a local, untracked Notepad file. Record: **S3 bucket**, **CloudFront distribution domain**, **User pool ID**, **App client ID**, **Cognito domain prefix**, **Identity pool ID**. Never commit notes containing credentials. Lab test passwords are provided below only because they are prescribed by the training lab; do not reuse them elsewhere.
>
> **Execution rule:** The words **LEFT NAV**, **MAIN PANEL**, **CLOUD9 EXPLORER**, **CLOUD9 EDITOR**, and **CLOUD9 BASH** identify exactly where to act. Never paste JavaScript assignment lines into Bash. An ordinary `$` prompt alone does **not** prove that an AWS command succeeded: check for errors.
>
> **Interface note:** Cognito console labels may have changed. Follow the named settings, and stop to compare screenshots if an option is missing. Commands below are for the **Cloud9 Linux shell** unless otherwise stated. Keep `npm start` running in its terminal until explicitly told to stop.

## 0. Access the lab — Steps 1–3
- [x] **1.** Select **Start Lab**; wait for the AWS status indicator to turn green. You can extend time with Start Lab before expiry.
- [x] **2.** Select the **AWS** link to open the AWS Management Console; allow pop-ups if blocked.
- [x] **3.** Arrange the Console and instructions/runbook side by side.

## 1. Prepare the Birds application — Steps 4–17
- [x] **4.** In lab instructions select **AWS Details**.
- [x] **5.** Open **Cloud9url** in a new tab.
- [x] **6.** Create the local Notepad fields listed above.
- [x] **7.** In **Cloud9 → bottom panel → Bash terminal** (prompt ending `$`), paste the following **four shell commands**. Press Enter after the final line; wait for setup to finish. Stop if a command fails:

```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/10-lab-mod9-guided-Cognito/code.zip

unzip code.zip

cd resources

. ./setup.sh



```

- [ ] **8.** **CLOUD9 BASH:** At the end of setup output, find `The S3 bucket name is:` and `The CloudFront distribution domain is:`. Copy the exact values (not the example values) and record the **S3 bucket** and **CloudFront distribution domain** in Notepad.
- [ ] **9.** In **CLOUD9 EXPLORER (left file tree)**, expand `website/scripts`.
- [ ] **10.** In **CLOUD9 EDITOR**, open `config.js` (not the Bash terminal).
- [ ] **11.** In the **config.js editor**, replace `<cloudfront-domain>` in `CONFIG.BASE_NODE_SERVER_STR` with the **full** distribution domain, retaining `https://`.

```javascript
CONFIG.BASE_NODE_SERVER_STR = "https://YOUR_DISTRIBUTION.cloudfront.net";
```

- [ ] **12.** In **CLOUD9 EDITOR**, save `config.js` with **Ctrl+S**.
- [ ] **13.** Close the `config.js` editor tab using its **X**; leave Cloud9 open.
- [ ] **14.** In **CLOUD9 BASH (bottom terminal)**, upload the website. Replace `PASTE_EXACT_BUCKET_FROM_STEP_8` with the **actual bucket from setup output**. Do not use the CloudFront domain, an example bucket, or an old lab bucket. These are **shell commands**, not `config.js` content:

```bash
S3_BUCKET='PASTE_EXACT_BUCKET_FROM_STEP_8'
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

- [ ] **15.** Start the Node.js server in the **Cloud9 Linux shell** and **leave this terminal running**:

```bash
cd /home/ec2-user/environment/node_server
npm start
```

  **Expected:** `Live on port: 8080`.
- [ ] **16.** In AWS Console search, open **CloudFront**.
- [ ] **17.** Locate the lab distribution; wait until status is **Enabled** (the lab may display Deploying first).

**STOP & VERIFY:** Step 14 must show successful `upload:` lines and **no** `NoSuchBucket`, `AccessDenied`, or other AWS CLI errors. If `head-bucket` fails, **stop** and recheck the exact bucket name in Step 8; do not proceed merely because `$` returned. Node server must show `Live on port: 8080` and remain running. CloudFront distribution must be deployed/enabled.

## 2. Review unauthenticated behavior — Steps 18–23
- [ ] **18.** Open `https://YOUR_DISTRIBUTION.cloudfront.net` in a browser.
- [ ] **19.** Open **BIRDS** and select a bird image; descriptions are public.
- [ ] **20.** Select **BACK** (scroll if needed).
- [ ] **21.** Select **SIGHTINGS**.
- [ ] **22.** Select **LOGIN**; confirm access-denied message and select **Dismiss**.
- [ ] **23.** Close the Birds tab; keep Cloud9 and the Node server running.

**STOP & VERIFY:** Public content works; protected login does not yet work.

## 3. Create and configure the Cognito user pool — Steps 24–27
- [ ] **24.** Open **Amazon Cognito** in AWS Console.
- [ ] **25.** In **Cognito LEFT NAV**, select **User pools**.
- [ ] **26.** In **MAIN PANEL**, select **Create user pool**.
- [ ] **27a.** In **MAIN PANEL → Set up your application**, choose **Traditional web application**; name `bird_app_client`; sign-in identifier **Username**; required sign-up attribute **email**.
- [ ] **27b.** In **MAIN PANEL**, set the complete return/callback URL (including `/callback.html`): `https://YOUR_DISTRIBUTION.cloudfront.net/callback.html`; select **Create user directory**.
- [ ] **27c.** Select **View login page**, inspect it, then close the tab.
- [ ] **27d.** Go to **Cognito LEFT NAV → User pools**; in **MAIN PANEL**, open the newly created pool. Select **Rename**, set `bird_app`, and **record User pool ID** in Notepad.
- [ ] **27e.** In **MAIN PANEL → Recommendations**, select app client `bird_app_client`; then open **Login pages → Edit** in the app client page.
- [ ] **27f.** In **Login pages edit panel**, confirm **Authorization code grant** and additionally select **Implicit grant**. Keep **Email** and **OpenID** scopes, clear **Phone**, then save. **Caution:** Implicit grant is prescribed by this training lab; for new production apps prefer authorization code with PKCE.
- [ ] **27g.** In **app client MAIN PANEL**, **record Client ID** (not client secret). Open the app client settings **Edit** control; under **Authentication flows**, select only `ALLOW_USER_PASSWORD_AUTH` (Console label may read **Sign in with username and password**) and clear all other flow checkboxes; save. **Caution:** This is lab-specific and may differ from recommended production settings.
- [ ] **27h.** In **Cognito LEFT NAV → Branding → Domain**, locate the Cognito domain URL. Record **only its hostname prefix**: for `https://example.auth.us-east-1.amazoncognito.com`, record `example` (no `https://`, no `.auth...`).

**STOP & VERIFY:** Pool `bird_app`, client `bird_app_client`, return URL and login settings saved; all three Cognito identifiers recorded.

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

**STOP & VERIFY:** Both users exist; `admin` is a member of `Administrators`. The Console may request an email or temporary-password options not specified by the PDF; do not guess if blocked.

## 5. Integrate user pool into application — Steps 44–56
- [ ] **44.** Return to Cloud9.
- [ ] **45.** Stop Node server with **Ctrl+C** in its running terminal.
- [ ] **46.** Expand `website/scripts`.
- [ ] **47.** Open `config.js`.
- [ ] **48.** In **CLOUD9 EDITOR** (never Bash), uncomment these four lines (remove leading `//`). **Preserve the exact variable names already present in the source file**:

```javascript
CONFIG.COGNITO_DOMAIN_STR = "<cognito-domain>";
CONFIG.COGNITO_USER_POOL_ID_STR = "<cognito-user-pool-id>";
CONFIG.COGNITO_USER_POOL_CLIENT_ID_STR = "<cognito-app-client-id>";
CONFIG.CLOUDFRONT_DISTRO_STR = "<cloudfront-distribution>";
```

- [ ] **49.** In **CLOUD9 EDITOR**, replace placeholders using the values recorded **during this new lab session**. Copy the block below as a **template only**; replace each quoted placeholder before saving. The lab specifically requires the **Cognito domain prefix** and the **CloudFront distribution prefix** (not full URLs). **Use `CONFIG.CLOUDFRONT_DISTRO_STR` exactly as in the PDF/source**, not `CLOUDFRONT_DISTR_STR`.

```javascript
CONFIG.COGNITO_DOMAIN_STR = "PASTE_COGNITO_DOMAIN_PREFIX";
CONFIG.COGNITO_USER_POOL_ID_STR = "PASTE_USER_POOL_ID";
CONFIG.COGNITO_USER_POOL_CLIENT_ID_STR = "PASTE_APP_CLIENT_ID";
CONFIG.CLOUDFRONT_DISTRO_STR = "PASTE_CLOUDFRONT_PREFIX_ONLY";
```

  Example extraction: `https://abc.auth.us-east-1.amazoncognito.com` → `abc`; `d123.cloudfront.net` → `d123`. **Do not copy any IDs from a previous lab session.**
- [ ] **50.** Save `config.js`.
- [ ] **51.** In **CLOUD9 BASH**, redeploy the website. Set the bucket variable again using the exact current lab bucket; verify it exists before upload:

```bash
S3_BUCKET='PASTE_EXACT_BUCKET_FROM_STEP_8'
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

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

**STOP & VERIFY:** Both client and server use the same **current-session user pool ID**; `CONFIG.COGNITO_DOMAIN_STR` and `CONFIG.CLOUDFRONT_DISTRO_STR` contain prefixes only; upload shows `upload:` lines with no errors; Node server stopped pending restart.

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

**STOP & VERIFY:** Ordinary user can access sightings but not admin page; `admin` can access admin page. If a JWT error occurs, the PDF recommends opening a new browser tab/window.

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

**STOP & VERIFY:** Existing identity pool trusts the newly created user pool/client; authenticated IAM role is assigned.

## 8. Integrate identity pool into application — Steps 78–88
- [ ] **78.** Return to Cloud9.
- [ ] **79.** Stop running Node server with **Ctrl+C**.
- [ ] **80.** Expand `website/scripts`.
- [ ] **81.** Open `config.js`.
- [ ] **82.** In **CLOUD9 EDITOR**, uncomment the final `CONFIG.COGNITO_IDENTITY_POOL_ID_STR` line and replace its placeholder with the **identity pool ID** (not user pool ID).
- [ ] **83.** Save `config.js`.
- [ ] **84.** Open `website/scripts/auth.js`.
- [ ] **85.** In **CLOUD9 EDITOR → auth.js**, around line 91, replace `<cognito-user-pool-id>` in the `Logins` provider key with the **user pool ID** (not identity pool ID). Preserve the surrounding code:

```javascript
AWS.config.credentials = new AWS.CognitoIdentityCredentials({
  IdentityPoolId: CONFIG.COGNITO_IDENTITY_POOL_ID_STR,
  Logins: {
    "cognito-idp.us-east-1.amazonaws.com/YOUR_USER_POOL_ID": token_str_or_null
  }
});
```

- [ ] **86.** Save `auth.js`.
- [ ] **87.** In **CLOUD9 BASH**, redeploy updated website using the current lab bucket; verify the bucket before upload:

```bash
S3_BUCKET='PASTE_EXACT_BUCKET_FROM_STEP_8'
cd /home/ec2-user/environment && \
aws s3api head-bucket --bucket "$S3_BUCKET" && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

- [ ] **88.** Ensure Node server is running; if stopped, in **Cloud9 Linux shell**:

```bash
cd /home/ec2-user/environment/node_server
npm start
```

**STOP & VERIFY:** `config.js` contains **current-session** identity pool ID; `auth.js` provider key contains **current-session** user pool ID; upload has no errors; server running.

## 9. Test temporary AWS credentials — Steps 89–94
- [ ] **89.** Return to Birds site.
- [ ] **90.** Select **HOME** and refresh to load updated code.
- [ ] **91.** Select **REPORT**.
- [ ] **92.** Select **LOGIN** and sign in as `admin` if not already signed in.
- [ ] **93.** Select **REPORT** again if necessary.
- [ ] **94.** Select **VALIDATE MY TEMPORARY AWS CREDENTIALS**. Expected lab result: connection to DynamoDB table `BirdSightings` and **0 rows** (for the initial lab state).

**STOP & VERIFY:** Temporary AWS credentials are accepted and the app successfully queries DynamoDB. If row count differs, inspect actual data rather than assuming failure.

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
