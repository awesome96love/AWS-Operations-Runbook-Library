# AWS-COGNITO-001 — Securing Applications with Amazon Cognito

| Field | Value |
|---|---|
| Status | Initial execution draft — untested |
| Source | AWS Academy Guided Lab: Securing Applications by Using Amazon Cognito (98 numbered steps) |
| Environment | AWS Academy lab, Cloud9 terminal, AWS Console, Birds Node.js application |
| Services | Cognito user pools/identity pools, Cloud9, S3, CloudFront, IAM, DynamoDB |
| Estimated time | 60 minutes (lab estimate) |
| Date tested | Not yet tested |

> **Before starting:** Open a local, untracked Notepad file. Record: **S3 bucket**, **CloudFront distribution domain**, **User pool ID**, **App client ID**, **Cognito domain prefix**, **Identity pool ID**. Never commit notes containing credentials. Lab test passwords are provided below only because they are prescribed by the training lab; do not reuse them elsewhere.
>
> **Interface note:** Cognito console labels may have changed. Follow the named settings, and stop to compare screenshots if an option is missing. Commands below are for the **Cloud9 Linux shell** unless otherwise stated. Keep `npm start` running in its terminal until explicitly told to stop.

## 0. Access the lab — Steps 1–3
- [ ] **1.** Select **Start Lab**; wait for the AWS status indicator to turn green. You can extend time with Start Lab before expiry.
- [ ] **2.** Select the **AWS** link to open the AWS Management Console; allow pop-ups if blocked.
- [ ] **3.** Arrange the Console and instructions/runbook side by side.

## 1. Prepare the Birds application — Steps 4–17
- [ ] **4.** In lab instructions select **AWS Details**.
- [ ] **5.** Open **Cloud9url** in a new tab.
- [ ] **6.** Create the local Notepad fields listed above.
- [ ] **7.** In the **Cloud9 Linux shell**, download and install the sample app. Run together; inspect errors before proceeding:

```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/10-lab-mod9-guided-Cognito/code.zip && \
unzip code.zip && \
cd resources && \
. ./setup.sh
```

- [ ] **8.** From setup output, record the **S3 bucket** and **CloudFront distribution domain** in Notepad.
- [ ] **9.** In Cloud9 Explorer, expand `website/scripts`.
- [ ] **10.** Open `config.js`.
- [ ] **11.** Replace `<cloudfront-domain>` in `CONFIG.BASE_NODE_SERVER_STR` with the **full** distribution domain, retaining `https://`.

```javascript
CONFIG.BASE_NODE_SERVER_STR = "https://YOUR_DISTRIBUTION.cloudfront.net";
```

- [ ] **12.** Save `config.js`.
- [ ] **13.** Close its editor tab.
- [ ] **14.** In the **Cloud9 Linux shell**, upload website assets. Substitute your recorded bucket into the variable first:

```bash
S3_BUCKET='REPLACE_WITH_YOUR_BUCKET'
cd /home/ec2-user/environment && \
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

**STOP & VERIFY:** Website files uploaded; Node server running on port 8080; CloudFront distribution enabled.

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
- [ ] **25.** Select **User pools**.
- [ ] **26.** Select **Create user pool**.
- [ ] **27a.** On **Set up your application**, choose **Traditional web application**; name `bird_app_client`; sign-in identifier **Username**; required sign-up attribute **email**.
- [ ] **27b.** Return URL: `https://YOUR_DISTRIBUTION.cloudfront.net/callback.html`; select **Create user directory**.
- [ ] **27c.** Select **View login page**, inspect it, then close the tab.
- [ ] **27d.** Return to **User pools**, open the created pool, rename it `bird_app`, and **record User pool ID**.
- [ ] **27e.** Open app client `bird_app_client` from Recommendations; open **Login pages → Edit**.
- [ ] **27f.** Confirm **Authorization code grant** and additionally select **Implicit grant**. Keep **Email** and **OpenID** scopes, clear **Phone**, then save. **Caution:** Implicit grant is prescribed by this training lab; for new production apps prefer authorization code with PKCE.
- [ ] **27g.** **Record Client ID**. Edit the app client authentication flows: select `ALLOW_USER_PASSWORD_AUTH` and clear the other flow checkboxes; save. **Caution:** This is lab-specific and may differ from recommended production settings.
- [ ] **27h.** Open **Domain**; record the Cognito domain **prefix** (the part before `.auth.us-east-1.amazoncognito.com`). Confirm actual region/domain format before copying.

**STOP & VERIFY:** Pool `bird_app`, client `bird_app_client`, return URL and login settings saved; all three Cognito identifiers recorded.

## 4. Create users and administrator group — Steps 28–43
- [ ] **28.** Select **Overview**.
- [ ] **29.** Under User management, select **Users**.
- [ ] **30.** Select **Create user**.
- [ ] **31.** Set username `testuser` and lab-provided password `Lab-password1$` (use any additional required fields shown in the Console).
- [ ] **32.** Select **Create user**.
- [ ] **33.** Create second user `admin` with lab-provided password `Admin123$` (complete any additional required fields).
- [ ] **34.** Select **Create user**.
- [ ] **35.** Under User management, select **Groups**.
- [ ] **36.** Select **Create group**.
- [ ] **37.** Enter group name `Administrators`.
- [ ] **38.** Select **Create group**.
- [ ] **39.** Open `Administrators`.
- [ ] **40.** Select **Add user to group**.
- [ ] **41.** Select `admin`.
- [ ] **42.** Select **Add**.
- [ ] **43.** Return to **Overview**.

**STOP & VERIFY:** Both users exist; `admin` is a member of `Administrators`. The Console may request an email or temporary-password options not specified by the PDF; do not guess if blocked.

## 5. Integrate user pool into application — Steps 44–56
- [ ] **44.** Return to Cloud9.
- [ ] **45.** Stop Node server with **Ctrl+C** in its running terminal.
- [ ] **46.** Expand `website/scripts`.
- [ ] **47.** Open `config.js`.
- [ ] **48.** Uncomment these four lines (remove leading `//`):

```javascript
CONFIG.COGNITO_DOMAIN_STR = "<cognito-domain>";
CONFIG.COGNITO_USER_POOL_ID_STR = "<cognito-user-pool-id>";
CONFIG.COGNITO_USER_POOL_CLIENT_ID_STR = "<cognito-app-client-id>";
CONFIG.CLOUDFRONT_DISTRO_STR = "<cloudfront-distribution>";
```

- [ ] **49.** Replace each placeholder with your Notepad values. For `CLOUDFRONT_DISTRO_STR`, use **only the prefix before `.cloudfront.net`**; for Cognito domain use only its prefix.
- [ ] **50.** Save `config.js`.
- [ ] **51.** In **Cloud9 Linux shell**, redeploy website using the bucket variable (set it again if this is a different terminal):

```bash
S3_BUCKET='REPLACE_WITH_YOUR_BUCKET'
cd /home/ec2-user/environment && \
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

**STOP & VERIFY:** Both client and server use the same user pool ID; assets uploaded; Node server stopped pending restart.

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
- [ ] **67.** In Cognito Console, select **Identity pools**.
- [ ] **68.** Open existing `bird_app_id_pool` (**do not create another pool**).
- [ ] **69.** Record **Identity pool ID** in Notepad.
- [ ] **70.** Open **User access** tab.
- [ ] **71.** Select **Add identity provider**.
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
- [ ] **82.** Uncomment the final `CONFIG.COGNITO_IDENTITY_POOL_ID_STR` line and replace its placeholder with the **identity pool ID** (not user pool ID).
- [ ] **83.** Save `config.js`.
- [ ] **84.** Open `website/scripts/auth.js`.
- [ ] **85.** Around line 91, replace `<cognito-user-pool-id>` in the `Logins` provider key with the **user pool ID** (not identity pool ID). Preserve the surrounding code:

```javascript
AWS.config.credentials = new AWS.CognitoIdentityCredentials({
  IdentityPoolId: CONFIG.COGNITO_IDENTITY_POOL_ID_STR,
  Logins: {
    "cognito-idp.us-east-1.amazonaws.com/YOUR_USER_POOL_ID": token_str_or_null
  }
});
```

- [ ] **86.** Save `auth.js`.
- [ ] **87.** In **Cloud9 Linux shell**, redeploy updated website:

```bash
S3_BUCKET='REPLACE_WITH_YOUR_BUCKET'
cd /home/ec2-user/environment && \
aws s3 cp website "s3://${S3_BUCKET}/" --recursive --cache-control 'max-age=0'
```

- [ ] **88.** Ensure Node server is running; if stopped, in **Cloud9 Linux shell**:

```bash
cd /home/ec2-user/environment/node_server
npm start
```

**STOP & VERIFY:** `config.js` contains identity pool ID; `auth.js` provider key contains user pool ID; upload succeeded; server running.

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

## Maintenance notes — documentation only, not execution steps
- [ ] Verify whether Cognito **Login pages**, **Domain**, and **Authentication flows** match current Console layout (PDF step 27).
- [ ] Verify user creation requirements (email/temporary password) absent from PDF (steps 31–34).
- [ ] Review whether dual OAuth grants and `ALLOW_USER_PASSWORD_AUTH` are necessary for this legacy sample; do not silently change lab settings.
- [ ] Check Cloud9 availability and pre-provisioned `bird_app_id_pool` in the lab account (steps 4–5, 67–68).
- [ ] Confirm whether NETC 3300 requires screenshots; this PDF specifies **no screenshot capture steps**.
- [ ] Record any GUI mismatches, failed commands, changed paths, and fixes during execution for v1.1.
