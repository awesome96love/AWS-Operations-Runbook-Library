# Creating a VPC Peering Connection

AWS Academy | Guided Lab | NETC 3300 / ITNW 2475

Estimated guide duration: 30 minutes. CLI infrastructure workflow executed successfully on December 2, 2026; ITNW 2475 score reported: 30/30.

## Prepare — VS Code and PowerShell

- [ ] 1. Start Lab and wait for the green AWS indicator. If needed, Start Lab again to extend the timer.
- [ ] 2. Open the AWS console using the green indicator; allow pop-ups if blocked.
- [ ] 3. Keep the guide, console and VS Code available. Retain the lab Region.
- [ ] Check course screenshot requirements before creating resources. NETC 3300 Module 6 Assignment 1 requires Steps 15 and 20; use the console branch at Step 15 if that screenshot is required. ITNW 2475 screenshot requirements were not independently established.
- [ ] Open a local PowerShell terminal in VS Code.

```powershell
aws --version
aws configure list-profiles
```

- [ ] Open AWS Details and reveal the current lab CLI credentials.
- [ ] Open the local credentials file (outside the repository).

```powershell
code "$env:USERPROFILE\.aws\credentials"
```

- [ ] Add or replace only the vpc-peering profile with the current lab's access key, secret key and session token. Preserve other profiles. Use the exact lowercase header below; do not leave a second differently capitalized profile. Save with Ctrl+S and close the file.

```ini
[vpc-peering]
aws_access_key_id = CURRENT_ACCESS_KEY
aws_secret_access_key = CURRENT_SECRET_KEY
aws_session_token = CURRENT_SESSION_TOKEN
```

- [ ] Configure the profile Region (us-east-1 was used in the successful session; confirm the current lab Region first).

```powershell
aws configure set region us-east-1 --profile vpc-peering
aws configure set output json --profile vpc-peering
aws sts get-caller-identity --profile vpc-peering
```

- [ ] Verify the returned account matches the current lab console and the assumed role is the lab role. Do not proceed if authentication fails.

If credentials are missing, run `aws configure list-profiles` and `aws configure list --profile vpc-peering`. Profile names are case-sensitive; correct the header and save. Expired credentials must be replaced with fresh credentials from the active lab. Never commit credentials or session output to GitHub.

Keep the same PowerShell session throughout. Variables below store current-session IDs; replace every placeholder before executing its block. If the terminal closes, recover the values from discovery commands. A trailing backtick continues a PowerShell command; do not add spaces after it. Every AWS command explicitly selects the lab profile.

## Task 1 — Create a VPC peering connection

- [ ] 4. Discover VPCs (CLI equivalent of opening VPC).

```powershell
aws ec2 describe-vpcs `
    --profile vpc-peering `
    --query 'Vpcs[].{Name:Tags[?Key==`Name`].Value|[0],VpcID:VpcId,CIDR:CidrBlock,State:State}' `
    --output table
```

- [ ] Confirm Lab VPC is available with CIDR 10.0.0.0/16 and Shared VPC is available with CIDR 10.5.0.0/16. Ignore unrelated VPCs.
- [ ] Capture their IDs in variables.

```powershell
$LabVpc = "CURRENT_LAB_VPC_ID"
$SharedVpc = "CURRENT_SHARED_VPC_ID"
```

- [ ] 5. Inspect existing peering connections before creating one.

```powershell
aws ec2 describe-vpc-peering-connections `
    --profile vpc-peering --output table
```

- [ ] 6. Create Lab-Peer with Lab VPC as requester and Shared VPC as accepter, in the same lab account and Region. If the matching connection already exists, reuse it instead of creating another; inspect its status first.

```powershell
aws ec2 create-vpc-peering-connection `
    --vpc-id $LabVpc `
    --peer-vpc-id $SharedVpc `
    --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=Lab-Peer}]' `
    --profile vpc-peering
```

The requester initiates the connection; the accepter must approve it. The tag assigns the display name. Capture the returned pcx- ID.

- [ ] Store the peering ID and inspect status.

```powershell
$PeerId = "CURRENT_PCX_ID"
aws ec2 describe-vpc-peering-connections `
    --vpc-peering-connection-ids $PeerId `
    --profile vpc-peering --output json
```

- [ ] 7. When status is pending-acceptance, accept the request. If initiating-request, wait and inspect again. Skip acceptance if already active.

```powershell
aws ec2 accept-vpc-peering-connection `
    --vpc-peering-connection-id $PeerId `
    --profile vpc-peering
```

- [ ] Verify status is active before configuring routes.

```powershell
aws ec2 describe-vpc-peering-connections `
    --vpc-peering-connection-ids $PeerId `
    --profile vpc-peering `
    --query 'VpcPeeringConnections[0].Status.Code' `
    --output text
```

## Task 2 — Configure route tables

- [ ] 8. Discover route tables.

```powershell
aws ec2 describe-route-tables `
    --profile vpc-peering `
    --query 'RouteTables[].{Name:Tags[?Key==`Name`].Value|[0],RouteTableID:RouteTableId,VpcID:VpcId}' `
    --output table
```

- [ ] 9. Identify Lab Public Route Table and confirm it belongs to Lab VPC. Also capture Shared-VPC Route Table for Step 11.

```powershell
$LabRoute = "CURRENT_LAB_PUBLIC_ROUTE_TABLE_ID"
$SharedRoute = "CURRENT_SHARED_ROUTE_TABLE_ID"
aws ec2 describe-route-tables `
    --route-table-ids $LabRoute $SharedRoute `
    --profile vpc-peering `
    --query 'RouteTables[].{ID:RouteTableId,Routes:Routes}' `
    --output json
```

- [ ] Check that neither required destination already has a route. If a correct route exists, skip its creation. If a conflicting route exists, investigate before modifying it. Preserve existing routes.
- [ ] 10. Add the forward route: destination 10.5.0.0/16, target Lab-Peer.

```powershell
aws ec2 create-route `
    --route-table-id $LabRoute `
    --destination-cidr-block 10.5.0.0/16 `
    --vpc-peering-connection-id $PeerId `
    --profile vpc-peering
```

Expected: Return true. The destination is the remote network, not the local VPC.

- [ ] 11. Confirm Shared-VPC Route Table belongs to Shared VPC using the discovery output above.
- [ ] 12. Add the return route: destination 10.0.0.0/16, target the same Lab-Peer.

```powershell
aws ec2 create-route `
    --route-table-id $SharedRoute `
    --destination-cidr-block 10.0.0.0/16 `
    --vpc-peering-connection-id $PeerId `
    --profile vpc-peering
```

- [ ] Verify both routes are active and use the same peering ID.

```powershell
aws ec2 describe-route-tables `
    --route-table-ids $LabRoute $SharedRoute `
    --profile vpc-peering `
    --query 'RouteTables[].{Name:Tags[?Key==`Name`].Value|[0],PeeringRoutes:Routes[?VpcPeeringConnectionId!=null].{Destination:DestinationCidrBlock,Target:VpcPeeringConnectionId,State:State}}' `
    --output json
```

Peering establishes a private path; the two routes direct requests and responses through it. If a route is blackhole, inspect the peering status and target ID. Do not recreate the VPCs.

## Task 3 — Enable VPC Flow Logs

- [ ] 13. Confirm $SharedVpc is the database VPC, CIDR 10.5.0.0/16.
- [ ] 14. Inspect existing flow logs on Shared VPC.

```powershell
aws ec2 describe-flow-logs `
    --filter "Name=resource-id,Values=$SharedVpc" `
    --profile vpc-peering
```

- [ ] 15. Prepare flow log creation by checking the destination group and IAM role.

```powershell
aws logs describe-log-groups `
    --log-group-name-prefix ShareVPCFlowLogs `
    --profile vpc-peering
aws iam get-role `
    --role-name vpc-flow-logs-Role `
    --profile vpc-peering `
    --query 'Role.Arn' `
    --output text
```

- [ ] Capture the exact returned role ARN (capitalization may differ from the guide).

```powershell
$FlowRoleArn = "CURRENT_ROLE_ARN"
```

If a Step 15 screenshot is required, use this console branch instead of CLI creation in Step 16: VPC > Your VPCs > Shared VPC > Flow logs > Create flow log. Capture the creation screen before creating the resource. Set Name SharedVPCLogs, maximum aggregation interval 1 minute, destination CloudWatch Logs, destination group ShareVPCFlowLogs, existing IAM role vpc-flow-logs-Role (actual role capitalization may vary), filter All and default record format. Create once, capture the flow log ID from Step 14 discovery, then continue at Step 17. Do not also execute CLI creation. Screenshot framing is a suggested interpretation of the course checkpoint.

- [ ] 16a. CLI branch: create the destination log group only if the exact group does not already exist.

```powershell
aws logs create-log-group `
    --log-group-name ShareVPCFlowLogs `
    --profile vpc-peering
```

- [ ] Verify the log group exists.

```powershell
aws logs describe-log-groups `
    --log-group-name-prefix ShareVPCFlowLogs `
    --profile vpc-peering `
    --query 'logGroups[].logGroupName' `
    --output text
```

- [ ] 16b. Create the flow log if a matching flow log does not already exist. The command sets the name, VPC, destination, IAM role and one-minute aggregation interval together.

```powershell
aws ec2 create-flow-logs `
    --resource-type VPC `
    --resource-ids $SharedVpc `
    --traffic-type ALL `
    --log-destination-type cloud-watch-logs `
    --log-group-name ShareVPCFlowLogs `
    --deliver-logs-permission-arn $FlowRoleArn `
    --max-aggregation-interval 60 `
    --tag-specifications 'ResourceType=vpc-flow-log,Tags=[{Key=Name,Value=SharedVPCLogs}]' `
    --profile vpc-peering
```

Expected: FlowLogIds contains an fl- ID and Unsuccessful is empty. ALL captures accepted and rejected traffic; default record format and ALL were selected in the successful CLI session, not mandated by the guide. The IAM role authorizes delivery to CloudWatch. The aggregation interval is not a guarantee of delivery within 60 seconds.

- [ ] Capture the flow log ID.

```powershell
$FlowLogId = "CURRENT_FLOW_LOG_ID"
```

- [ ] 17. Verify the flow log configuration.

```powershell
aws ec2 describe-flow-logs `
    --flow-log-ids $FlowLogId `
    --profile vpc-peering --output json
```

Check ResourceId matches Shared VPC, Name tag SharedVPCLogs, FlowLogStatus ACTIVE, DeliverLogsStatus SUCCESS, TrafficType ALL, MaxAggregationInterval 60, LogGroupName ShareVPCFlowLogs, and the correct role ARN. If delivery is pending, allow time and check again. If creation fails, inspect Unsuccessful or the exact permission error; do not change IAM policies speculatively.

- [ ] 18. Inspect the CloudWatch log group streams (or open ShareVPCFlowLogs in CloudWatch and keep the tab available).

```powershell
aws logs describe-log-streams `
    --log-group-name ShareVPCFlowLogs `
    --profile vpc-peering --output table
```

An eni- stream with event timestamps confirms records are arriving. An empty list initially is normal; wait and retry rather than creating duplicate logs. Note the exact spelling: ShareVPCFlowLogs, not SharedVPCFlowLogs.

## Task 4 — Test application connectivity

- [ ] 19. Open AWS Details and capture EC2PublicIP and Endpoint from the current lab. CLI discovery below is an alternative; compare with AWS Details.
- [ ] 20. Discover the running App Server public IP.

```powershell
aws ec2 describe-instances `
    --filters "Name=vpc-id,Values=$LabVpc" `
    --profile vpc-peering `
    --query 'Reservations[].Instances[].{Name:Tags[?Key==`Name`].Value|[0],PublicIP:PublicIpAddress,State:State.Name}' `
    --output table
```

- [ ] Store the current public IP and open the browser.

```powershell
$AppIP = "CURRENT_APP_PUBLIC_IP"
Start-Process "http://$AppIP"
```

Do not paste a bare URL or the literal EC2PublicIP placeholder into PowerShell. Start-Process launches the default browser. Expected: inventory application requests database settings.

- [ ] SCREENSHOT — Step 20 (NETC 3300): capture the initial inventory application before changing settings.
- [ ] 21. Open Settings in the browser. Use the database Endpoint from AWS Details. Optional CLI discovery (output not reviewed during the successful session):

```powershell
aws rds describe-db-instances `
    --profile vpc-peering `
    --query 'DBInstances[].{Name:DBInstanceIdentifier,Endpoint:Endpoint.Address,Status:DBInstanceStatus,VPC:DBSubnetGroup.VpcId}' `
    --output table
```

- [ ] 21a. Enter the current database endpoint (hostname, not a web URL). If using CLI discovery, match the Shared VPC and AWS Details.
- [ ] 21b. Enter database name inventory.
- [ ] 21c. Enter username admin.
- [ ] 21d. Enter the password from Step 21 of the original lab guide. Do not save it in the runbook.
- [ ] 21e. Select Save and verify inventory records appear.

If Gateway Timeout or database connection failure occurs, verify active peering, both routes, correct subnet associations, endpoint and credentials before inspecting security groups or network ACLs. Do not modify preconfigured security settings without evidence. Shared VPC has no internet gateway; successful application access demonstrates the intended private database path.

## Task 5 — Analyze VPC Flow Logs

- [ ] 22. Return to ShareVPCFlowLogs in CloudWatch or use the CLI below.
- [ ] 23. Identify the eni- stream from Step 18; select it in the console if reviewing there.
- [ ] 24. Allow several minutes after application traffic for records to arrive.
- [ ] 25. Retrieve records containing port 3306 (CLI verification command provided during the lab; output not reviewed).

```powershell
aws logs filter-log-events `
    --log-group-name ShareVPCFlowLogs `
    --filter-pattern '"3306"' `
    --profile vpc-peering `
    --query 'events[].message' `
    --output text
```

If the filter yields no records, inspect the stream directly in CloudWatch; wait and refresh. The filter is a text search, not proof that 3306 occupies a port field.

- [ ] 25a. Identify source/destination private IPs, ENI, account, source/destination ports, action and log status using the field order below.

```text
version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status
```

- [ ] 25b. Confirm TCP (protocol 6), port 3306 in the source or destination port field, ACCEPT and OK. Requests typically have destination port 3306; responses have source port 3306. Use current private IPs, not the inconsistent example IP in the guide. ACCEPT indicates permitted traffic; OK indicates normal logging status.

## Submit and review

- [ ] 26. In AWS Academy select Submit > Yes.
- [ ] 27. Review Grades if results do not appear after a few minutes. Record score.
- [ ] 28. Select Details > View Submission Report. If objectives failed, investigate and correct before resubmitting. The last submission is recorded.
- [ ] Confirm applicable screenshot evidence is saved before ending the lab (NETC 3300 Steps 15 and 20).
- [ ] 29. Select End Lab > Yes; confirm Ended AWS Lab Successfully.

## References and validation

- Original AWS Academy guide: Guided Lab: Creating a VPC Peering Connection, pages 1–5, Steps 1–29.
- https://docs.aws.amazon.com/vpc/latest/peering/create-vpc-peering-connection.html
- https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html
- https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-peering-connection.html
- https://docs.aws.amazon.com/cli/latest/reference/ec2/create-route.html
- https://docs.aws.amazon.com/cli/latest/reference/ec2/create-flow-logs.html
- https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html
- https://docs.aws.amazon.com/cli/latest/reference/logs/filter-log-events.html

Audit: all 29 original steps and required settings represented. CLI commands replace console navigation where practical; browser and Academy actions remain manual. Screenshot branch retained for NETC 3300. Current session IDs and credentials removed. The revised document itself has not been independently rerun end-to-end.

Execution evidence (December 2, 2026): AWS CLI 2.34.17 on Windows PowerShell; authentication, VPC discovery, peering creation and active status, both active routes, IAM role lookup, flow log creation, CloudWatch stream delivery, EC2 discovery and browser launch confirmed. Complete Step 17 output, optional RDS discovery, final inventory records, Step 25 output, detailed grading report and End Lab confirmation were not independently reviewed in chat. The user reported 30/30 for ITNW 2475. This is grader-confirmed by user report, not an independently inspected grading report. No new live AWS execution was performed while revising this file.
