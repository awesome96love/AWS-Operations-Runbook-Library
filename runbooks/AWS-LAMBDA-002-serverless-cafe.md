# Implementing a Serverless Architecture for the Café

AWS Academy Cloud Architecting — Challenge lab | NETC 3300 / ITNW 2475

## Start and source code

- [ ] 1. Start Lab; wait for the AWS indicator to turn green.
- [ ] 2. Open the AWS Console using the AWS link.
- [ ] 3. Arrange the console and lab instructions side by side.
- [ ] 4. Download both original ZIP files using the live lab guide: salesAnalysisReportDataExtractor.zip and salesAnalysisReport.zip.
- [ ] 5. Extract and examine both archives; retain the original ZIP files for upload. No local Python installation or execution is required.
- [ ] 6. Open AWS Details → Access the multiple choice questions.
- [ ] 7. Answer Question 1 and submit.

Answer all five questions now to save time (original steps 7, 12, 17, 20, 26). Submit each individually.

| Question | Option | Answer |
|---|---|---|
| 1 | 2 | The folder contains any Python packages that are used by the Lambda function. |
| 2 | 2 | The Lambda function must be able to communicate with the RDS instance. |
| 3 | 1 | Yes. The topic ARN can be stored in Systems Manager Parameter Store (or Secrets Manager with appropriate code and permissions). |
| 4 | 2 | No. |
| 5 | 3 | Use the logs from Amazon CloudWatch Logs and review them for errors. |

The live question page may say Module 13 while Canvas says Module 14. Match the lab title. Question 3 may reference Systems Manager rather than Secrets Manager.

## Task 2 — DataExtractor

- [ ] 8. EC2 → Security Groups → Create security group.

  - Name: `LambdaSG`
  - Description: `Lambda database access` (chosen value)
  - VPC: Lab VPC (10.0.0.0/16 in validated session)
  - Inbound: none
  - Outbound: All traffic, `0.0.0.0/0`

- [ ] 9. Edit inbound rules on the database security group (DB-SG in the observed console; DatabaseSG in the guide).

  - Preserve existing rule; add MYSQL/Aurora, TCP 3306, source Custom → LambdaSG.
  - Save rules; verify both inbound rules are present.

- [ ] 10. Lambda → Event Functions → Create function; author from scratch.

  - Function name: `salesAnalysisReportDataExtractor`
  - Runtime: Python 3.13; architecture x86_64 (default).
  - Custom execution role → existing role: `salesAnalysisReportDERole`
  - Additional settings → VPC → enable and configure:
    - Lab VPC; Private subnet 1 (10.0.1.0/24) and Private subnet 2 (10.0.2.0/24).
    - Security group: LambdaSG only.
    - Save VPC side panel; create Event Function.
  - Wait until creation completes before editing.

- [ ] 11. Configure the DataExtractor function.

  1. Code → Code source → Update → Upload a .zip file → upload `salesAnalysisReportDataExtractor.zip` → Save.
  2. Runtime settings → Edit → handler:

     ```text
     salesAnalysisReportDataExtractor.lambda_handler
     ```

  3. Save; Configuration → General configuration → Edit.
  4. Description: `Lambda function to extract data from database`; memory 128 MB; timeout 0 min 30 sec. Save.
  5. Verify the uploaded source and package folder are visible. Do not test independently: the function requires database parameters from the report function.

- [ ] 12. Verify Question 2 was submitted (option 2).

## Task 3 — Report function

- [ ] 13. Lambda → Event Functions → Create function.

  - Name: `salesAnalysisReport`
  - Runtime: Python 3.13; x86_64 (default).
  - Custom execution role → existing role: `salesAnalysisReportRole`
  - VPC disabled. Create Event Function.
  - Verify the role does NOT end in DERole.

- [ ] 14. Configure the report function.

  1. Code → Update → Upload a .zip file → `salesAnalysisReport.zip` → Save.
  2. Runtime settings → Edit → handler:

     ```text
     salesAnalysisReport.lambda_handler
     ```

  3. Save; Configuration → General configuration → Edit.
  4. Description: `Lambda function to generate and send the daily sales report`; memory 128 MB; timeout 0 min 30 sec. Save.

## Task 4 — SNS

- [ ] 15. SNS → Topics → Create topic.

  - Type: Standard; name: `SalesReportTopic`; display name: `Sales Report Topic`.
  - Create topic; copy its ARN from the current session.
  - NETC 3300: capture screenshot of topic details now. ITNW 2475: no screenshot requirement known; verify current course instructions.

- [ ] 16. Lambda → salesAnalysisReport → Configuration → Environment variables → Edit → Add environment variable.

  - Key: `topicARN` (case-sensitive)
  - Value: current SNS topic ARN, not a subscription ARN.

    ```text
    arn:aws:sns:us-east-1:<CURRENT_ACCOUNT_ID>:SalesReportTopic
    ```

  - Save and verify.

- [ ] 17. Verify Question 3 was submitted (Yes).

## Task 5 — Email subscription

- [ ] 18. SNS → SalesReportTopic → Create subscription; protocol Email; endpoint an accessible email address. Create subscription.
- [ ] 19. Open the AWS confirmation email and click Confirm subscription; check Junk if necessary. Refresh SNS and verify Confirmed status.
- [ ] 20. Verify Question 4 was submitted (No).

## Task 7 — Create trigger BEFORE testing (intentional reordered execution)

- [ ] 24. Lambda → salesAnalysisReport → Add trigger → EventBridge.

  - Create a new rule; name: `DailySalesReport` (chosen value).
  - Rule type: Schedule expression (Legacy).
  - Choose a daily UTC time a few minutes ahead of the current time. Example (00:30 UTC daily):

    ```text
    cron(30 0 * * ? *)
    ```

  - Replace minute and hour with the desired UTC values; use 24-hour UTC, not local time.
  - Click Add, not Continue in EventBridge Scheduler. Lambda adds invocation permissions automatically in this workflow.
  - Verify the trigger exists and targets salesAnalysisReport. This legacy rule workflow earned full grader credit in NETC 3300.
  - Original guide mentions Continue to create rule and mySchedulerRole; the observed legacy workflow did not prompt for a role. If the console no longer offers this workflow, inspect the available options before creating a different resource.
  - NETC 3300: capture Step 24 screenshot now, ideally showing rule name, enabled state, schedule and Lambda target. ITNW 2475: verify course requirements.

## Task 6 — Test once, then prioritize submission

- [ ] 21. Lambda → salesAnalysisReport → Test → Create new event; name SalesReportTest (chosen value); private; synchronous; default hello-world JSON. Save.
- [ ] 22. Run Test; verify successful response (statusCode 200, body Sale Analysis Report sent.) and check email for Daily Sales Analysis Report.
- [ ] 23. If test fails, inspect the exact error and follow the applicable troubleshooting below. If successful, mark not applicable.

  - AccessDeniedException on secretsmanager:GetSecretValue: check report function execution role. In the prior attempt it incorrectly used salesAnalysisReportDERole. Configuration → Permissions → Execution role → Edit → existing salesAnalysisReportRole → Save; wait and retest once. Do not modify IAM policies.
  - No body in returned data / Runtime.ExitError: inspect DataExtractor logs, not just report logs. Lambda → DataExtractor → Monitor → View CloudWatch logs; open latest stream in `/aws/lambda/salesAnalysisReportDataExtractor`.
  - MySQL error 3159, insecure transport prohibited while require_secure_transport=ON: known unresolved lab compatibility issue. The bundled PyMySQL 0.10.1 client does not configure TLS in the supplied connection code. Do not disable database encryption or repeatedly retry. For this repeat attempt, proceed directly to submission if this error recurs. Record the failure; do not claim email delivery succeeded.
  - Other database connection errors: verify VPC, both private subnets, LambdaSG outbound and DB-SG inbound TCP 3306 from LambdaSG.
  - Timeout: verify both functions use 30 seconds. Handler errors: verify exact handler names and ZIP contents.
  - If needed, use the submission report to identify missing resources before retrying.

## Finish Task 7 and submit

- [ ] 25. Check email for the scheduled report. If TLS error recurs or delivery is not verified, record this step as incomplete and proceed; do not wait unnecessarily.
- [ ] 26. Verify Question 5 was submitted (option 3).
- [ ] 27. AWS Academy → Submit → Yes.
- [ ] 28. Review Grades if results do not appear after a couple of minutes. Target 35/35. Resubmit after any required corrections; latest submission counts.
- [ ] 29. Details → View Submission Report. Verify six resource objectives at 5/5 each and five questions at 1/1 each. If daily event is missing, inspect the existing rule and target before creating anything else.
- [ ] 30. End Lab → Yes; verify Ended AWS Lab Successfully. Capture required evidence before ending.

## References and validation

- Original AWS Academy guide: Implementing a Serverless Architecture for the Café, steps 1–30.
- NETC 3300 Module 7 Assignment 4 rubric: screenshots after steps 15 and 24, 10 points each, Word document with student name and title.
- [AWS Lambda VPC configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [EventBridge scheduled rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)
- [RDS MySQL TLS requirements](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-ssl-connections.require-ssl.html)
- [RDS certificate bundles](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)

Validation: NETC 3300 attempt on 2026-11-30 earned 35/35; all five answers and six resource objectives verified by grader. End-to-end email report delivery was not verified because of MySQL TLS error 3159. A certificate-backed client correction was discussed but not deployed or tested; no untested code is included in the execution checklist. The reordered trigger-before-test sequence is an intentional efficiency change for ITNW 2475 and has not yet been executed in that order. All original steps 1–30 are accounted for. Use only current-session resource IDs and ARNs; do not publish credentials or personal email addresses.
