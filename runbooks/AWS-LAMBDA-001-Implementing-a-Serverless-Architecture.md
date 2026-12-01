# AWS-LAMBDA-001 — Implementing a Serverless Architecture on AWS
# 
Guided lab | NETC 3300 / ITNW 2475 | Estimated duration: 40 minutes

## Session values

- Region: retain lab region (verified session: us-east-1)
- Bucket: inventory-<number> (choose a unique number each session)
- Dashboard URL: AWS Details
- SNS endpoint: your email address

## Start lab

- [ ] 1. Start Lab; wait for the AWS indicator to turn green.
- [ ] 2. Open the AWS Console using the AWS link; allow pop-ups if needed.
- [ ] 3. Arrange the console and live instructions side by side. Do not change region.

## Task 1 — Create Load-Inventory

- [ ] 4. Open Lambda in the AWS Console.
- [ ] 5. Choose Create function (Event Function).
- [ ] 6. Select Author from scratch and configure the function.

  - Name: `Load-Inventory`
  - Runtime source: AWS-managed runtimes
  - Runtime: Python 3.12 (verified replacement for guide's Python 3.8)
  - Architecture: x86_64 (ARM64 off)
  - Additional settings → Custom execution role → enable; select existing role `Lambda-Load-Inventory-Role`.
  - Leave other settings at defaults.

- [ ] 7. Choose Create Event Function; verify success banner.
- [ ] 8. Under Code source, open lambda_function.py.
- [ ] 9. Select all default code and delete it.
- [ ] 10. Paste the following lab code into the editor (not a terminal).

```python
import json, urllib, boto3, csv

s3 = boto3.resource('s3')
dynamodb = boto3.resource('dynamodb')
inventoryTable = dynamodb.Table('Inventory')

def lambda_handler(event, context):
    print("Event received by Lambda function: " + json.dumps(event, indent=2))
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'])
    localFilename = '/tmp/inventory.txt'
    try:
        s3.meta.client.download_file(bucket, key, localFilename)
    except Exception as e:
        print(e)
        print('Error getting object {} from bucket {}. Make sure they exist and your bucket is in the same region as this function.'.format(key, bucket))
        raise e
    with open(localFilename) as csvfile:
        reader = csv.DictReader(csvfile, delimiter=',')
        rowCount = 0
        for row in reader:
            rowCount += 1
            print(row['store'], row['item'], row['count'])
            try:
                inventoryTable.put_item(
                    Item={
                        'Store': row['store'],
                        'Item': row['item'],
                        'Count': int(row['count'])})
            except Exception as e:
                print(e)
                print("Unable to insert data into DynamoDB table".format(e))
        return "%d counts inserted" % rowCount
```

- [ ] 11. Save (Ctrl+S or File → Save), then Deploy in the editor sidebar.

  Verify Lambda Deployed and successful update banner. Do not manually test with the default event.

## Task 2 — Configure S3 event

- [ ] 12. Open S3.
- [ ] 13. Choose Create bucket.
- [ ] 14. Enter a unique inventory-<number> bucket name; retain region and general purpose defaults.
- [ ] 15. Choose Create bucket. If the name is unavailable, change the number and retry.

  **Screenshot — NETC 3300, step 15:** Capture successful creation with bucket name visible.

- [ ] 16. Open the new bucket (skip navigation if already inside).
- [ ] 17. Open Properties.
- [ ] 18. Under Event notifications, choose Create event notification.

  - Event name: `Load-Inventory`
  - Prefix/suffix: blank
  - Event types: All object create events
  - Destination: Lambda function
  - Lambda function: `Load-Inventory`

- [ ] 19. Save changes; verify notification appears.

## Task 3 — Test loading

- [ ] 20. Download all six CSV files from the live lab instructions using right-click → Save Link As.

  - inventory-berlin.csv
  - inventory-calcutta.csv
  - inventory-karachi.csv
  - inventory-pusan.csv
  - inventory-shanghai.csv
  - inventory-springfield.csv

  If Vocareum displays “Please login again,” return to the original lab tab and use Save Link As instead of opening the link. Verify downloaded content begins with `store,item,count`, not an HTML login page. Do not end the lab to resolve this issue.

- [ ] 21. Open the bucket's Objects tab.
- [ ] 22. Choose Upload.
- [ ] 23. Choose Add files; select inventory-berlin.csv (or another single lab CSV).
- [ ] 24. Choose Upload; verify success.
- [ ] 25. Open AWS Details in the live instructions.
- [ ] 26. Copy the complete Dashboard URL.
- [ ] 27. Open the URL in a new tab; verify inventory appears. Keep the tab open.

  Berlin should show six items. If empty, verify upload, deployed code and S3 notification; consult instructor if unresolved.

- [ ] 28. Open DynamoDB.
- [ ] 29. Choose Tables.
- [ ] 30. Select Inventory.
- [ ] 31. Choose Explore table items; verify Store, Item and Count records.

## Task 4 — Configure SNS notifications

- [ ] 32. Open SNS.
- [ ] 33. Enter topic name NoStock in the create topic workflow.
- [ ] 34. Choose Next step (or open Create topic if presented directly).
- [ ] 35. Keep Standard selected; name must be NoStock.
- [ ] 36. Choose Create topic.
- [ ] 37. On the NoStock topic page, choose Create subscription.
- [ ] 38. Select Email protocol and enter your email address; verify NoStock topic ARN.
- [ ] 39. Choose Create subscription.
- [ ] 40. Open the confirmation email and choose Confirm subscription; verify Confirmed status.

## Task 5 — Create Check-Stock

- [ ] 41. Open Lambda.
- [ ] 42. Choose Create function → Author from scratch.
- [ ] 43. Configure the function.

  - Name: `Check-Stock`
  - Runtime: Python 3.12 (AWS-managed)
  - Architecture: x86_64
  - Additional settings → Custom execution role → enable; select existing role `Lambda-Check-Stock-Role`.

- [ ] 44. Choose Create Event Function.
- [ ] 45. Open lambda_function.py in Code source.
- [ ] 46. Delete default code.
- [ ] 47. Paste the following lab code into the editor.

```python
import json, boto3

def lambda_handler(event, context):
    print("Event received by Lambda function: " + json.dumps(event, indent=2))
    for record in event['Records']:
        newImage = record['dynamodb'].get('NewImage', None)
        if newImage:
            count = int(record['dynamodb']['NewImage']['Count']['N'])
            if count == 0:
                store = record['dynamodb']['NewImage']['Store']['S']
                item = record['dynamodb']['NewImage']['Item']['S']
                message = store + ' is out of stock of ' + item
                print(message)
                sns = boto3.client('sns')
                alertTopic = 'NoStock'
                snsTopicArn = [t['TopicArn'] for t in sns.list_topics()['Topics']
                               if t['TopicArn'].lower().endswith(':' + alertTopic.lower())][0]
                sns.publish(
                    TopicArn=snsTopicArn,
                    Message=message,
                    Subject='Inventory Alert!',
                    MessageStructure='raw'
                )
    return 'Successfully processed {} records.'.format(len(event['Records']))
```

- [ ] 48. Save, then Deploy; verify successful update.
- [ ] 49. Stay inside Check-Stock in Lambda. Under Function overview choose Add trigger; select DynamoDB and table Inventory. Leave remaining settings at defaults.
- [ ] 50. Choose Add; verify Configuration → Triggers shows DynamoDB: Inventory, state Enabled.

## Task 6 — Test complete system

- [ ] 51. Open S3.
- [ ] 52. Open your inventory bucket.
- [ ] 53. Choose Upload.
- [ ] 54. Choose Add files and upload a different inventory CSV (Calcutta if Berlin was first).
- [ ] 55. Refresh the Inventory System dashboard; verify both stores appear in All Stores and check for Inventory Alert! email.

  **Screenshot — NETC 3300, step 55:** Capture dashboard showing both stores.

  If no email arrives, wait a few minutes for the DynamoDB trigger to activate and upload a different inventory file. Check subscription confirmation and trigger state if unresolved.

- [ ] 56. Upload multiple remaining inventory files together; refresh dashboard and check notifications.

  Expected: additional store records and out-of-stock alerts. If all six files were uploaded, all six stores should appear.

## Submit and end lab

- [ ] 57. Choose Submit in live lab instructions; confirm Yes.
- [ ] 58. If results do not appear after a couple of minutes, choose Grades. Resubmit after any corrections.
- [ ] 59. Review Submission Report and resolve required objectives if needed.
- [ ] 60. Choose End Lab → Yes; verify Ended AWS Lab Successfully.

## Validation

- Original source: Guided Lab: Implementing a Serverless Architecture on AWS, five pages, steps 1–60 (2023).
- Source reconciliation: all 60 steps retained, including required screenshot reminders and end-lab procedure.
- AWS execution: November 30, 2026, NETC 3300; user reported 40/40. Both Lambda deployments, Python 3.12 runtime, bucket creation and enabled DynamoDB trigger visually verified.
- Dashboard and SNS workflow completion reported by user; step 55 screenshot and email contents not independently inspected. Step 56 individual results and end-lab completion not independently confirmed.
- CSV download issue resolved by user after Save Link As guidance; exact recovery action not independently observed.
- Code above preserves lab logic with comments omitted, indentation normalized, and PDF-wrapped error string restored. This transcription is syntax-checked locally; the exact Markdown copy has not yet been deployed in AWS.
- ITNW 2475 repeat execution pending. Current SNS navigation alternatives are not screenshot-verified.

## References

- Original AWS Academy live lab instructions and supplied PDF.
- AWS Lambda runtimes: https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html
- S3 event notifications: https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html
- Lambda with DynamoDB: https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html
- SNS email subscriptions: https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html
