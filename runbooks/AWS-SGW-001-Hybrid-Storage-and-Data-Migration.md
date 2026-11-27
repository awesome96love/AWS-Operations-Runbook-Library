# AWS-SGW-001 — Configuring Hybrid Storage and Migrating Data with AWS Storage Gateway S3 File Gateway

Guided lab | Estimated duration: 90 minutes

## Session capture — Notepad

- [ ] Open Notepad and copy the following template. Fill in values as you encounter them. Keep session URLs and identifiers out of GitHub.

```text
Source bucket (us-east-1):
Destination bucket (us-west-2):
Gateway public IPv4:
Gateway private IPv4:
Generated NFS mount command:
InstanceSessionURL:
```

## Access the lab

- [ ] 1. Start Lab. Wait for the AWS indicator to turn green and AWS Details to appear. Extend the timer with Start Lab before expiration if needed.
- [ ] 2. Open the AWS console using the AWS link. Allow pop-ups if blocked.
- [ ] 3. Arrange the console and instructions side by side. Change Regions only where directed.

## Task 1 — Review architecture

- [ ] Review the data path: On-Prem Linux Server → NFS share → S3 File Gateway on EC2 → source S3 bucket (N. Virginia) → cross-Region replication → destination S3 bucket (Oregon).

## Task 2 — Create primary and secondary S3 buckets

- [ ] 4. Open S3 in the AWS console.
- [ ] 5. Choose Create bucket.
- [ ] 6. Configure the primary bucket in N. Virginia (us-east-1). Use a globally unique name and enable Bucket Versioning. Select General purpose if prompted. Record the name in Notepad.
- [ ] 7. Choose Create bucket.
- [ ] 8. Configure a second bucket in Oregon (us-west-2). Use a different globally unique name and enable Bucket Versioning. Record the name in Notepad.
- [ ] 9. Choose Create bucket.

Success: Both buckets exist in their respective Regions with versioning enabled.

## Task 3 — Enable cross-Region replication

- [ ] 10. Open the primary bucket in N. Virginia.
- [ ] 11. Open Management → Replication rules → Create replication rule.
- [ ] 12. Configure the replication rule using the following settings.

Rule name:

```text
crr-full-bucket
```

  - Status: Enabled.
  - Scope: Apply to all objects in the bucket.
  - Destination: Choose a bucket in this account → Browse S3 → select the Oregon destination bucket → Choose path.
  - IAM role: Select the existing role below.

```text
S3-CRR-Role
```

- [ ] 13. Save the rule. If prompted about existing objects, retain the default selection and submit; the test upload occurs after rule creation.
- [ ] 14. Return to the primary bucket.
- [ ] 15. Choose Upload. Use a small, non-sensitive local file (for example, a blank text file).
- [ ] 16. Choose Add files and select the test file.
- [ ] 17. Choose Upload.
- [ ] 18. Open the destination bucket in Oregon and refresh until the test file appears.

- [ ] Capture screenshot 1: destination bucket showing the replicated test file.

## Task 4 — Configure S3 File Gateway and NFS share

### Deploy the appliance

- [ ] 19. Open Storage Gateway.
- [ ] 20. Verify the console is in N. Virginia (us-east-1). Switch from Oregon if necessary.
- [ ] 21. Choose Create gateway and configure the gateway.

Gateway name:

```text
File Gateway
```

  - Time zone: GMT -5:00 Eastern Time (US & Canada), Bogota, Lima.
  - Gateway type: Amazon S3 File Gateway.
  - Host platform: Amazon EC2.
  - Launch EC2 instance: Customize your settings.

- [ ] 22. Confirm N. Virginia again, then choose Launch instance under Set up gateway on Amazon EC2. The link selects the gateway AMI in a new EC2 tab.
- [ ] 23. Configure the EC2 instance. Verify the EC2 wizard is also in N. Virginia.

Instance name:

```text
File Gateway Appliance
```

Instance type:

```text
m5.xlarge
```

Key pair:

```text
vockey
```

  - Accept the preselected AWS Storage Gateway AMI.
  - Use only m5.xlarge in this lab.
  - Select the existing vockey key pair (lab Details → Show provides key information).

Troubleshooting: If vockey is missing, check the Region first. During execution, the wizard was in Oregon. Cancel the unsubmitted wizard, return to Storage Gateway in N. Virginia, and reopen Launch instance. Do not create a replacement key or reuse a regional AMI ID from the wrong Region. If the key remains absent, inspect available lab keys before proceeding.

- [ ] 24. Under Network settings, choose Edit and configure the following.

VPC:

```text
On-Prem-VPC
```

Subnet:

```text
On-Prem-Subnet
```

  - Auto-assign public IP: Enable.
  - Firewall: Select existing security group.
  - Select BOTH groups containing the following names (use Show all selected if necessary).

```text
FileGatewayAccess
OnPremSshAccess
```

  - The lab groups provide gateway connectivity (80, 443, 53, 123, 2049) and SSH (22). Do not modify their rules unnecessarily.

- [ ] 25. Under Configure storage, retain the existing 80 GiB gp3 root volume. Choose Add new volume and set its size to 150 GiB for cache storage.
- [ ] 26. Verify one instance, both security groups, correct network, and two volumes (80 + 150 GiB). Choose Launch instance.
- [ ] 27. Choose View all instances. Refresh until the appliance passes all three status checks (3/3).
- [ ] 28. Select File Gateway Appliance.
- [ ] 29. Copy its Public IPv4 address from Details into Notepad. This address is for activation, not the NFS mount.

### Activate and configure the gateway

- [ ] 30. Return to the original Storage Gateway setup tab.
- [ ] 31. Confirm that the EC2 instance has been launched by selecting the setup confirmation checkbox.
- [ ] 32. Choose Next.
- [ ] 33. Under Connect to AWS, enter the appliance public IPv4 address and select Publicly accessible as the service endpoint.
- [ ] 34. Choose Next.
- [ ] 35. Review and activate the gateway. Wait for the local cache disks to finish loading (approximately one minute).
- [ ] 36. Under Configure gateway, select Deactivate logging for CloudWatch log group and No alarm for CloudWatch alarms.
- [ ] 37. Choose Configure. Wait for the gateway status to become Running (approximately 1–2 minutes). Record the gateway private IPv4 from its Details page.

Troubleshooting: A CloudWatch `cloudwatch:PutMetricAlarm` authorization error appeared during the successful lab execution. If the gateway creation success banner is present, status is Running, logging is not enabled, and no alarms exist, continue. Do not recreate the gateway or change IAM permissions for this warning.

### Create the NFS file share

- [ ] 38. Select File Gateway and choose Create file share (the success banner also provides this action).
- [ ] 39. On the initial Create file share page, select File Gateway, NFS protocol, and the primary S3 bucket. Choose Customize configuration, NOT Create file share.

The initial page precedes the four-step wizard. Customization is required to select the existing IAM role instead of the default role creation option.

- [ ] 40. In wizard Step 1 (Choose gateway), verify File Gateway is selected. Retain Deactivate logging and leave optional tags empty.
- [ ] 41. Choose Next.
- [ ] 42. In wizard Step 2 (Connect S3), verify the primary bucket carried forward and select the existing IAM role containing FgwRole.

```text
FgwRole
```

  - Bucket prefix: blank.
  - Region: us-east-1.
  - Storage class: Standard.
  - Retain other defaults: no VPC endpoint, SSE-S3, guess media MIME type enabled, default file share name matching the bucket, upload events disabled.

- [ ] 43. Choose Next.
- [ ] 44. In wizard Step 3 (Control access), retain the default settings and choose Next.
- [ ] 45. In wizard Step 4 (Review and launch), verify NFS, primary bucket, and existing IAM role. Choose Create. Confirm successful creation.
- [ ] 46. On the file share details page, locate Example commands → On Linux. Copy the actual generated mount command into Notepad. Do not use the sample IP or bucket from the lab guide.

## Task 5 — Mount the file share and migrate data

Execution environment: AWS Systems Manager Session Manager on On-Prem Linux Server. Commands below are Bash commands, not local PowerShell commands.

- [ ] 47. In the lab instructions, choose Details → Show.
- [ ] 48. Copy InstanceSessionURL into a new browser tab to connect to the Linux server. Keep the URL private.
- [ ] 49. Switch to ec2-user and list the source data.

```bash
sudo su -l ec2-user
```

```bash
ls /media/data
```

Success: 20 PNG files are listed.

- [ ] 50. Create the mount directory.

```bash
sudo mkdir -p /mnt/nfs/s3
```

- [ ] 51. In Notepad, edit the generated command from Step 46. Replace the mount-path placeholder with the following path. Do not execute this path by itself or include the trailing asterisk printed in the guide.

```text
/mnt/nfs/s3
```

- [ ] 52. Prefix the edited command with sudo and execute it in Session Manager. The following is a template only; replace both placeholders with the current generated command values before running.

```bash
sudo mount -t nfs -o nolock,hard GATEWAY_PRIVATE_IP:/FILE_SHARE_NAME /mnt/nfs/s3
```

Troubleshooting: The guide's sample address and share name caused the mount to hang during execution. Press Ctrl+C if the incorrect mount attempt is still running. Run `df -h` to check whether the share mounted before retrying. Use the current gateway private IP and exact export path from Step 46. The corrected command succeeded in the lab.

- [ ] 53. Verify the mount.

```bash
df -h
```

Success: The NFS export appears mounted at `/mnt/nfs/s3`. The reported capacity may be 8.0E, as in the lab example. Do not copy files until the mount is confirmed.

- [ ] 54. Copy the 20 PNG files into the mounted share.

```bash
cp -v /media/data/*.png /mnt/nfs/s3
```

## Task 6 — Verify migration

- [ ] 55. Open S3 in the AWS console.
- [ ] 56. Open the primary bucket in N. Virginia and refresh until all 20 PNG files appear.
- [ ] 57. Open the destination bucket in Oregon and refresh until all 20 PNG files appear. The guide allows up to 15 minutes for replication; this is not a guaranteed maximum. The initial test file may also be present (21 objects total if retained).

- [ ] Capture screenshot 2: destination bucket showing the 20 replicated PNG files.

If files are missing, distinguish gateway upload delays (source bucket) from replication delays (destination bucket). Check the source first, then replication status and the existing rule before retrying the copy.

## Submit and end the AWS Academy lab

- [ ] 58. Choose Submit in the lab instructions.
- [ ] 59. Confirm Yes.
- [ ] 60. If results do not appear after a few minutes, choose Grades. If corrections are needed, make them and resubmit; the last submission is recorded.
- [ ] 61. Open Details → View Submission Report and review the grader results.
- [ ] 62. After reviewing results and capturing evidence, choose End Lab → Yes. Confirm the successful lab termination message.

- [ ] Save the lab documentation using the lab title; keep the canonical runbook filename unchanged in the repository.

## Validation and source discrepancies

- Documentation audit: all original numbered steps 1–62 retained in sequence; Task 1 and both screenshot checkpoints included. Console changes incorporated from execution screenshots.
- Execution evidence: gateway Running despite alarm permission warning; customized file share wizard observed; corrected NFS mount verified by df -h. User reported successful lab completion. Individual replication screenshots, final grade, and cleanup were not independently inspected.
- Source discrepancy: the guide lists an S3 lifecycle policy as an objective and conclusion item but supplies no configuration procedure or policy values. No lifecycle rule was invented. Revisit only if the grader or instructor supplies requirements.
- Security: lab-only settings are not production recommendations. Do not publish live session URLs, keys, account identifiers, or unredacted screenshots.
- This revised Markdown has been reviewed against the guide and observed execution; it has not itself been rerun end-to-end.

## References

- Original AWS Academy guided lab: Configuring Hybrid Storage and Migrating Data with AWS Storage Gateway S3 File Gateway (2023).
- [AWS Storage Gateway requirements](https://docs.aws.amazon.com/filegateway/latest/files3/Requirements.html)
- [AWS S3 File Gateway documentation](https://docs.aws.amazon.com/filegateway/latest/files3/)
- [S3 replication requirements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-requirements.html)
- [S3 replication walkthrough](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-walkthrough1.html)
- [S3 replication troubleshooting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-troubleshoot.html)
