# Breaking a Monolithic Node.js Application into Microservices

AWS Academy guided lab | CLI-driven deployment | VS Code interactive checklist

## Before starting

Historical result: 75/75 on December 2, 2026, approximately 80 minutes including troubleshooting. The deployment commands were exercised in AWS. Final cutover (134–142) was omitted in that attempt; follow the original console procedure below. This revised document has not been replayed end to end. No previous account IDs, IP addresses, ARNs or revision numbers are required.

Architecture: browser → ALB HTTP 80 → path rule → IP target group HTTP 3000 → ECS task on EC2. ECR stores images; task definitions describe containers; services maintain desired task counts. The lab uses supplied legacy Node.js code and simulated JSON data, not a production design.

- [ ] Read the checklist and confirm the lab title and available time (guide estimates two hours).
- [ ] Check the college assignment for any screenshot requirements; none are specified in the original lab guide. Capture required evidence before ending the lab.
- [ ] Open this Markdown file in local VS Code with Interactive Checkboxes preview. Run AWS commands only in the browser Lab IDE, not local PowerShell.

Stop on errors or unexpected output. Inspect existing resources before retrying. Never paste shell prompts or expected output as commands. Do not publish credentials, lab URLs/passwords, or session output containing secrets. All commands below use Bash. Run each block separately and check its result before moving on.

## Access and Task 1 — Environment

- [ ] 1. Start Lab; wait for the AWS indicator to turn green. Refresh the session using Start Lab before time expires if needed.
- [ ] 2. Select AWS to open the console; allow pop-ups if blocked.
- [ ] 3. Arrange console and lab instructions side by side.
- [ ] 4. Open AWS Details.
- [ ] 5. Privately capture LabIDEURL and LabIDEPassword for this session only.
- [ ] 6. Open LabIDEURL in a new browser tab.
- [ ] 7. Enter LabIDEPassword in code-server and select Submit.
- [ ] Verify the Lab IDE terminal and tools. This first terminal is Bash 1.

```bash
whoami
hostname
pwd
aws --version
docker --version
node --version
npm --version
jq --version
aws sts get-caller-identity
aws configure get region
```

Expected: ec2-user, lab EC2 host, working AWS identity, region us-east-1. Do not proceed in a personal AWS account. If jq is unavailable, use raw curl output and AWS CLI JSON instead of installing tools without permission.

- [ ] 8. Download and extract the supplied files in Bash 1.

```bash
cd ~/environment
ls -la
```

If the three lab folders already exist, inspect them rather than overwriting your work. For a fresh environment:

```bash
curl -s https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/19-lab-mod14-guided-ECS/s3/lab-files-ms-node-js.tar.gz | tar -zxv
ls -l
```

Expected directories: 1-no-container, 2-containerized-monolith, 3-containerized-microservices. The pipe sends the archive directly to tar; z decompresses gzip, x extracts, v displays files.

## Task 2 — Run the original monolith

The guide repeats step numbers 7 and 8 here; labels below preserve that distinction.

- [ ] Task 2.1 step 7. Install the application dependencies in Bash 1.

```bash
cd ~/environment/1-no-container
npm install koa
npm install koa-router
```

- [ ] Task 2.2 step 8. Expand 1-no-container in the IDE Explorer; identify node_modules, db.json, index.js, package-lock.json, package.json and server.js.

- [ ] 9. Open package.json; review dependencies and start script (index.js).
- [ ] 10. Open db.json; identify four users, three threads and six posts.
- [ ] 11. Open index.js; review cluster/http/os imports, CPU count, leader and worker processes, and server.js invocation.
- [ ] 12. Open server.js; review database import, request logging, user/thread/post GET handlers, root and API readiness routes, and port 3000. No edits required.
- [ ] 13. Start the server in Bash 1.

```bash
npm start
```

Expected leader and worker messages. Leave this terminal running.

- [ ] 14. In the IDE terminal panel, select + / New Terminal. This second terminal is Bash 2 (primary deployment terminal for the remainder of the lab).
- [ ] 15. In Bash 2 retrieve users.

```bash
curl -fsS http://localhost:3000/api/users | jq .
```

- [ ] 16. In Bash 1 observe the GET request log and elapsed time.
- [ ] 17. In Bash 2 retrieve user 4 (Jake Storm).

```bash
curl -fsS http://localhost:3000/api/users/4 | jq .
```

- [ ] 18a. Retrieve threads.

```bash
curl -fsS http://localhost:3000/api/threads | jq .
```

- [ ] 18b. Retrieve posts in thread 1; observe corresponding logs in Bash 1.

```bash
curl -fsS http://localhost:3000/api/posts/in-thread/1 | jq .
```

- [ ] 19. In Bash 1 press Ctrl+C to stop npm start. Return to Bash 2 and stay there for deployment.

curl -f fails on HTTP errors, -s suppresses progress, -S displays errors; jq formats JSON. Readiness messages are plain text, so do not pipe those into jq.

## Task 3 — Containerize the monolith

- [ ] 20. In Bash 2 enter the containerized monolith directory and review package.json (entry point server.js, no index.js).

```bash
cd ~/environment/2-containerized-monolith
ls -l
cat package.json
```

- [ ] 21. Review server.js (single process, Worker started message).

```bash
cat server.js
```

- [ ] 22. Review Dockerfile.

```bash
cat Dockerfile
```

Base image, WORKDIR /srv, application files, npm install, EXPOSE 3000, startup command node server.js. EXPOSE documents the port; it does not open a security group.

- [ ] Initialize Bash 2 session variables and disable paging.

```bash
export AWS_PAGER=""
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=$(aws configure get region)
ECR_REGISTRY="${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"
CLUSTER_NAME="mb-ecs-cluster"
printf '%s\n' "$ACCOUNT_ID" "$REGION" "$ECR_REGISTRY"
```

Verify a 12-digit account, us-east-1 and complete registry hostname. If missing, stop. Variables belong to this shell; switching terminals loses them. A colon or (END) indicates the pager; press q. Ctrl+C interrupts a stuck command but does not undo a completed AWS operation.

- [ ] 23. Inspect existing private ECR repositories (CLI replaces console navigation).

```bash
aws ecr describe-repositories --query 'repositories[].repositoryName' --output table
```

- [ ] 24–25. Create mb-repo only if absent.

```bash
aws ecr create-repository --repository-name mb-repo
```

- [ ] 27–28. Retrieve the repository URI; use Linux Bash commands instead of the console push-command dialog. The guide skips step 26.

```bash
MONOLITH_URI=$(aws ecr describe-repositories --repository-names mb-repo --query 'repositories[0].repositoryUri' --output text)
echo "$MONOLITH_URI"
```

- [ ] 29–31. Authenticate Docker to ECR.

```bash
aws ecr get-login-password --region "$REGION" | docker login --username AWS --password-stdin "$ECR_REGISTRY"
```

Expected Login Succeeded. The lab Docker credential storage warning is expected; never print the password.

- [ ] 32. Confirm the build directory.

```bash
cd ~/environment/2-containerized-monolith
pwd
```

- [ ] 33–36. Build the local image (the final dot is the build context).

```bash
docker build -t mb-repo .
```

- [ ] 37–40. Tag the image with the ECR repository URI.

```bash
docker tag mb-repo:latest "${MONOLITH_URI}:latest"
```

- [ ] 41–44. Push the image to ECR.

```bash
docker push "${MONOLITH_URI}:latest"
```

- [ ] 45–47. Verify the latest image tag and digest in ECR.

```bash
aws ecr describe-images --repository-name mb-repo --image-ids imageTag=latest --query 'imageDetails[].{Tags:imageTags,Digest:imageDigest}' --output json | jq .
```

- [ ] 48. Capture the monolith image URI.

```bash
MONOLITH_IMAGE="${MONOLITH_URI}:latest"
echo "$MONOLITH_IMAGE"
```

## Task 4 — Deploy the monolith

### 4.1 Cluster and networking

- [ ] Discover the current lab VPC and subnets in Bash 2.

```bash
aws ec2 describe-vpcs --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,Tags:Tags}' --output json
```

Identify IDE VPC by its Name tag; do not use the default VPC. Enter its current ID at the prompt.

```bash
read -r -p 'IDE VPC ID: ' VPC_ID
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query 'Subnets[].{ID:SubnetId,AZ:AvailabilityZone,PublicIP:MapPublicIpOnLaunch,Tags:Tags}' --output json
aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" --query 'SecurityGroups[].{ID:GroupId,Name:GroupName}' --output table
```

Identify the three public subnets by their lab names and confirm public routes in VPC console → Route tables → subnet associations and routes (0.0.0.0/0 to internet gateway). Public IP assignment alone does not establish public routing. Identify ECSSG, not the IDE or default SG.

- [ ] Capture current subnet and SG IDs (one public subnet per AZ).

```bash
read -r -p 'Public subnet 1 ID: ' SUBNET_1
read -r -p 'Public subnet 2 ID: ' SUBNET_2
read -r -p 'Public subnet 3 ID: ' SUBNET_3
read -r -p 'ECSSG ID: ' ECS_SG
aws ec2 describe-security-groups --group-ids "$ECS_SG" --output json
```

Expected lab SG inbound HTTP 80 from 0.0.0.0/0 and TCP 3000 from IDE VPC CIDR, outbound all. If different, inspect guide and console; do not blindly widen access. These interactive read commands are a documentation adaptation, not replay-tested.

- [ ] 49. In AWS console search Elastic Container Service (ECS).
- [ ] 50. Choose Clusters in left navigation; check mb-ecs-cluster does not already exist.
- [ ] 51a. Choose Create cluster; enter mb-ecs-cluster.
- [ ] 51b. Infrastructure: select Amazon EC2 instances / Self-managed instances. If Fargate is automatically included in newer UI, leave it; services will explicitly use EC2.
- [ ] 51c. Create new Auto Scaling group; On-demand, t2.medium, Amazon Linux 2023 ECS container instance AMI.
- [ ] 51d. EC2 instance role: Create new role, ecsInstanceRole, default AmazonEC2ContainerServiceforEC2Role policy, no additional policy. If the correct role already exists, select it instead.
- [ ] 51e. Minimum and maximum capacity both 2; leave SSH key none and root volume default (30 GiB observed).
- [ ] 51f. Select IDE VPC, all three public subnets, existing ECSSG only; remove default SG. Public IP assignment: use subnet setting.
- [ ] 52. Choose Create and wait for cluster creation.
- [ ] 53. Open mb-ecs-cluster and confirm Active.
- [ ] 54. Open Infrastructure tab and confirm two registered container instances. Also verify in Bash 2:

```bash
aws ecs describe-clusters --clusters "$CLUSTER_NAME" --query 'clusters[].{Name:clusterName,Status:status,Instances:registeredContainerInstancesCount}' --output table
```

Do not proceed until ACTIVE and 2. Auto Scaling describe was denied by the IDE role in the validated attempt; console creation worked. Do not attempt to bypass permissions.

### 4.2 Task definition

- [ ] 55. ECS console → Task definitions. Check existing families.
- [ ] 56a. Choose Create new task definition, family mb-task, EC2 only. Under Task execution role choose Create new role (if ecsTaskExecutionRole already exists, reuse it).
- [ ] 56b. In the role creation dialog use ecsTaskExecutionRole, default AmazonECSTaskExecutionRolePolicy, No additional policy; create role. Return to Bash 2 without creating a task definition in the console.
- [ ] 56c. Retrieve role and check existing task definitions.

```bash
EXECUTION_ROLE_ARN=$(aws iam get-role --role-name ecsTaskExecutionRole --query 'Role.Arn' --output text)
echo "$EXECUTION_ROLE_ARN"
aws ecs list-task-definitions --status ACTIVE --output table
```

- [ ] 56d. Register mb-task if absent. Use the monolith image, not the users image (the guide contains a wording error).

```bash
aws ecs register-task-definition \
  --family mb-task --requires-compatibilities EC2 \
  --network-mode awsvpc --cpu 512 --memory 1024 \
  --execution-role-arn "$EXECUTION_ROLE_ARN" \
  --container-definitions "[{\"name\":\"mb-container\",\"image\":\"$MONOLITH_IMAGE\",\"essential\":true,\"portMappings\":[{\"containerPort\":3000,\"protocol\":\"tcp\"}]}]" \
  --query 'taskDefinition.{Family:family,Revision:revision,Status:status}'
```

- [ ] 57. Verify and capture the actual task definition ARN (never assume revision 2).

```bash
aws ecs describe-task-definition --task-definition mb-task --query 'taskDefinition.{Family:family,CPU:cpu,Memory:memory,Network:networkMode,Status:status,Containers:containerDefinitions}' --output json | jq .
MONOLITH_TASK=$(aws ecs describe-task-definition --task-definition mb-task --query 'taskDefinition.taskDefinitionArn' --output text)
echo "$MONOLITH_TASK"
```

512 CPU units = 0.5 vCPU; 1024 MiB = 1 GiB. awsvpc gives each task its own network interface/IP. Execution role lets ECS retrieve images; it is not the EC2 instance role or application task role.

### 4.3 Load balancer and service (58–63)

- [ ] 58. Inspect existing load balancers and target groups before creating anything.

```bash
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName' --output table
aws elbv2 describe-target-groups --query 'TargetGroups[].TargetGroupName' --output table
```

- [ ] 59a. Create internet-facing ALB if absent.

```bash
ALB_ARN=$(aws elbv2 create-load-balancer --name mb-load-balancer \
  --subnets "$SUBNET_1" "$SUBNET_2" "$SUBNET_3" --security-groups "$ECS_SG" \
  --scheme internet-facing --type application --ip-address-type ipv4 \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
echo "$ALB_ARN"
```

- [ ] 59b. Create IP target group if absent.

```bash
MONOLITH_TG_ARN=$(aws elbv2 create-target-group --name mb-target \
  --protocol HTTP --port 3000 --vpc-id "$VPC_ID" --target-type ip \
  --health-check-protocol HTTP --health-check-path / \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
echo "$MONOLITH_TG_ARN"
```

- [ ] 59c. Create listener on HTTP 80 (not 3000).

```bash
LISTENER_ARN=$(aws elbv2 create-listener --load-balancer-arn "$ALB_ARN" \
  --protocol HTTP --port 80 --default-actions "Type=forward,TargetGroupArn=$MONOLITH_TG_ARN" \
  --query 'Listeners[0].ListenerArn' --output text)
echo "$LISTENER_ARN"
aws elbv2 wait load-balancer-available --load-balancer-arns "$ALB_ARN"
aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" --output json
```

- [ ] 59d. Check existing services; only create if mb-ecs-service is absent.

```bash
aws ecs list-services --cluster "$CLUSTER_NAME" --output table
```

- [ ] 60. Create the EC2 service, one desired task, existing ECSSG only, all public subnets, no task public IP.

```bash
aws ecs create-service --cluster "$CLUSTER_NAME" --service-name mb-ecs-service \
  --task-definition "$MONOLITH_TASK" --launch-type EC2 --desired-count 1 \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_1,$SUBNET_2,$SUBNET_3],securityGroups=[$ECS_SG],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=$MONOLITH_TG_ARN,containerName=mb-container,containerPort=3000" \
  --query 'service.{Name:serviceName,Status:status,Desired:desiredCount}'
```

- [ ] 61. Wait and verify ACTIVE, desired 1, running 1, pending 0.

```bash
aws ecs wait services-stable --cluster "$CLUSTER_NAME" --services mb-ecs-service
aws ecs describe-services --cluster "$CLUSTER_NAME" --services mb-ecs-service --query 'services[].{Name:serviceName,Status:status,Desired:desiredCount,Running:runningCount,Pending:pendingCount}' --output table
aws elbv2 describe-target-health --target-group-arn "$MONOLITH_TG_ARN" --query 'TargetHealthDescriptions[].{IP:Target.Id,Port:Target.Port,Health:TargetHealth.State}' --output table
```

Expected healthy on port 3000. ECS registers targets automatically. If not healthy, inspect events and target health reason before changing anything (troubleshooting below).

- [ ] 62. Capture ALB DNS.

```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" --query 'LoadBalancers[0].DNSName' --output text)
echo "http://$ALB_DNS"
```

- [ ] 63. Open printed HTTP URL in browser; Ready to receive requests.
- [ ] 64. Open the same URL in a new browser tab (or test in Bash 2).

```bash
curl -fsS "http://$ALB_DNS/"; echo
```

- [ ] 65a. Test API readiness.

```bash
curl -fsS "http://$ALB_DNS/api"; echo
```

- [ ] 65b. Test users (four).

```bash
curl -fsS "http://$ALB_DNS/api/users" | jq .
```

- [ ] 65c. Test threads (three).

```bash
curl -fsS "http://$ALB_DNS/api/threads" | jq .
```

- [ ] 65d. Test posts in thread 2.

```bash
curl -fsS "http://$ALB_DNS/api/posts/in-thread/2" | jq .
```

## Task 5 — Refactor and containerize microservices

- [ ] 66. Return to Lab IDE, Bash 2.
- [ ] 67. Expand 3-containerized-microservices in Explorer.
- [ ] 68a. Expand posts, threads, users; compare db.json, Dockerfile and package.json with monolith (same supplied files).
- [ ] 68b. Review each server.js; each implements its own resource routes plus / and /api readiness, listens on 3000.

```bash
cd ~/environment/3-containerized-microservices
for SERVICE in users posts threads; do
  echo "===== $SERVICE ====="
  cat "$SERVICE/server.js"
done
```

- [ ] 69–70. Inspect private repositories (CLI replaces console navigation).

```bash
aws ecr describe-repositories --query 'repositories[].repositoryName' --output table
```

- [ ] 71–72. Create users repository if absent.
### Required college screenshot — Step 72

- [ ] Open the AWS Management Console.
- [ ] Navigate to Elastic Container Registry.
- [ ] Select Private repositories.
- [ ] Verify that mb-users-repo exists.
- [ ] Capture a screenshot showing the repository.
- [ ] Save the screenshot as Step-072.png.
- [ ] Return to the Lab IDE and continue.
- [ ] 73. Create threads repository if absent.
- [ ] 74. Create posts repository if absent.

If all three are absent, run the validated loop once; if partially created, run only the missing repository command, e.g. aws ecr create-repository --repository-name mb-posts-repo.

```bash
for SERVICE in users threads posts; do
  aws ecr create-repository --repository-name "mb-${SERVICE}-repo" --query 'repository.repositoryUri' --output text || break
done
aws ecr describe-repositories --query 'repositories[].repositoryName' --output table
```

Expected four repositories including mb-repo. A for loop repeats the same operation for each name; || break stops on failure. It does not roll back earlier successful operations.

- [ ] Verify Bash 2 registry and authenticate again if necessary.

```bash
echo "$ECR_REGISTRY"
aws ecr get-login-password --region "$REGION" | docker login --username AWS --password-stdin "$ECR_REGISTRY"
```

If registry is blank, restore ACCOUNT_ID, REGION, ECR_REGISTRY from Task 3. The prior failure `/mb-users-repo:latest` was caused by an empty registry variable in a different terminal.

- [ ] 75–88. Build, tag and push users image.
- [ ] 93–97. Build, tag and push threads image.
- [ ] 102–106. Build, tag and push posts image.

The following tested loop performs all three groups of steps, including directory changes and replacing console copy/paste. Check each box only after its Completed message. If interrupted, inspect ECR and change the loop's list to only unfinished services.

```bash
for SERVICE in users threads posts; do
  echo "===== Processing $SERVICE ====="
  cd "$HOME/environment/3-containerized-microservices/$SERVICE" || break
  REPO="mb-${SERVICE}-repo"
  IMAGE="${ECR_REGISTRY:?Registry variable missing}/${REPO}:latest"
  docker build -t "$REPO" . || break
  docker tag "${REPO}:latest" "$IMAGE" || break
  docker push "$IMAGE" || break
  echo "===== Completed $SERVICE ====="
done
```

- [ ] 89–91. Verify users image latest tag and digest.
- [ ] 98–100. Verify threads image latest tag and digest.
- [ ] 107–109. Verify posts image latest tag and digest.

```bash
for SERVICE in users threads posts; do
  echo "===== $SERVICE ====="
  aws ecr describe-images --repository-name "mb-${SERVICE}-repo" --image-ids imageTag=latest --query 'imageDetails[].{Tags:imageTags,Digest:imageDigest}' --output json | jq .
done
```

- [ ] 92. Capture users image URI.
- [ ] 101. Capture threads image URI.
- [ ] 110. Capture posts image URI.

```bash
USERS_IMAGE="${ECR_REGISTRY}/mb-users-repo:latest"
THREADS_IMAGE="${ECR_REGISTRY}/mb-threads-repo:latest"
POSTS_IMAGE="${ECR_REGISTRY}/mb-posts-repo:latest"
printf '%s\n' "$USERS_IMAGE" "$THREADS_IMAGE" "$POSTS_IMAGE"
```

## Task 6 — Deploy microservices

### 6.1 Task definitions

- [ ] 111–112. Inspect existing task definitions and role.

```bash
aws ecs list-task-definitions --status ACTIVE --output table
EXECUTION_ROLE_ARN=$(aws iam get-role --role-name ecsTaskExecutionRole --query 'Role.Arn' --output text)
printf '%s\n' "$EXECUTION_ROLE_ARN" "$ECR_REGISTRY"
```

- [ ] 113–114. Register users task.
- [ ] 115–118. Register posts task.
- [ ] 119–122. Register threads task.

Run the tested loop if none of these families exist. If partially completed, edit only the service list to omit completed families. Each must use EC2, 512 CPU, 1024 memory, awsvpc, matching container name and image, port 3000.

```bash
for SERVICE in users posts threads; do
  echo "===== Registering $SERVICE ====="
  IMAGE="${ECR_REGISTRY:?Registry missing}/mb-${SERVICE}-repo:latest"
  aws ecs register-task-definition \
    --family "mb-${SERVICE}-task" --requires-compatibilities EC2 \
    --network-mode awsvpc --cpu 512 --memory 1024 \
    --execution-role-arn "${EXECUTION_ROLE_ARN:?Role missing}" \
    --container-definitions "[{\"name\":\"mb-${SERVICE}-container\",\"image\":\"$IMAGE\",\"essential\":true,\"portMappings\":[{\"containerPort\":3000,\"protocol\":\"tcp\"}]}]" \
    --query 'taskDefinition.{Family:family,Revision:revision,Status:status}' --output table || break
done
```

- [ ] Verify all task definitions and capture actual revisions.

```bash
for SERVICE in users posts threads; do
  aws ecs describe-task-definition --task-definition "mb-${SERVICE}-task" --query 'taskDefinition.{ARN:taskDefinitionArn,CPU:cpu,Memory:memory,Network:networkMode,Containers:containerDefinitions}' --output json | jq .
done
USERS_TASK=$(aws ecs describe-task-definition --task-definition mb-users-task --query 'taskDefinition.taskDefinitionArn' --output text)
POSTS_TASK=$(aws ecs describe-task-definition --task-definition mb-posts-task --query 'taskDefinition.taskDefinitionArn' --output text)
THREADS_TASK=$(aws ecs describe-task-definition --task-definition mb-threads-task --query 'taskDefinition.taskDefinitionArn' --output text)
```

### 6.2 Target groups, listener rules and services (123–129)

The original wizard combines these operations; the tested CLI approach separates them to isolate failures. Do not create the same resources again in the console.

- [ ] 123. Verify current cluster, ALB, listener and networking variables in Bash 2.

```bash
printf '%s\n' "$CLUSTER_NAME" "$ALB_ARN" "$VPC_ID" "$LISTENER_ARN" "$SUBNET_1" "$SUBNET_2" "$SUBNET_3" "$ECS_SG"
aws elbv2 describe-target-groups --query 'TargetGroups[].{Name:TargetGroupName,Port:Port,Type:TargetType,HealthPath:HealthCheckPath}' --output table
```

Only mb-target should exist before creation. If a variable is empty, use the recovery section. The server.js review confirms root / is a valid health check for each microservice.

- [ ] 124 target group. Create mb-users-target.
- [ ] 126 target group. Create mb-posts-target.
- [ ] 128 target group. Create mb-threads-target.

```bash
for SERVICE in users posts threads; do
  aws elbv2 create-target-group --name "mb-${SERVICE}-target" \
    --protocol HTTP --port 3000 --vpc-id "${VPC_ID:?VPC missing}" --target-type ip \
    --health-check-protocol HTTP --health-check-path / \
    --query 'TargetGroups[].{Name:TargetGroupName,Port:Port,Type:TargetType}' --output table || break
done
```

- [ ] Verify four target groups, all IP type, port 3000, health path /.

```bash
aws elbv2 describe-target-groups --query 'TargetGroups[].{Name:TargetGroupName,Port:Port,Type:TargetType,HealthPath:HealthCheckPath}' --output table
USERS_TG_ARN=$(aws elbv2 describe-target-groups --names mb-users-target --query 'TargetGroups[0].TargetGroupArn' --output text)
POSTS_TG_ARN=$(aws elbv2 describe-target-groups --names mb-posts-target --query 'TargetGroups[0].TargetGroupArn' --output text)
THREADS_TG_ARN=$(aws elbv2 describe-target-groups --names mb-threads-target --query 'TargetGroups[0].TargetGroupArn' --output text)
printf '%s\n' "$USERS_TG_ARN" "$POSTS_TG_ARN" "$THREADS_TG_ARN"
```

- [ ] Inspect existing rules; only default should exist initially.

```bash
aws elbv2 describe-rules --listener-arn "$LISTENER_ARN" --output json
```

- [ ] 124 listener rule. Create priority 1 users rule.

```bash
aws elbv2 create-rule --listener-arn "$LISTENER_ARN" --priority 1 \
  --conditions 'Field=path-pattern,Values=/api/users*' \
  --actions "Type=forward,TargetGroupArn=$USERS_TG_ARN" --no-cli-pager
```

- [ ] 126 listener rule. Create priority 2 posts rule.

```bash
aws elbv2 create-rule --listener-arn "$LISTENER_ARN" --priority 2 \
  --conditions 'Field=path-pattern,Values=/api/posts*' \
  --actions "Type=forward,TargetGroupArn=$POSTS_TG_ARN" --no-cli-pager
```

- [ ] 128 listener rule. Create priority 3 threads rule.

```bash
aws elbv2 create-rule --listener-arn "$LISTENER_ARN" --priority 3 \
  --conditions 'Field=path-pattern,Values=/api/threads*' \
  --actions "Type=forward,TargetGroupArn=$THREADS_TG_ARN" --no-cli-pager
```

- [ ] Verify all four rules including correct target ARNs.

```bash
aws elbv2 describe-rules --listener-arn "$LISTENER_ARN" --query 'Rules[].{Priority:Priority,Path:Conditions[].Values[],Target:Actions[].TargetGroupArn}' --output json | jq .
```

Priority 1 users, 2 posts, 3 threads, default mb-target. Wildcards match resource paths and their suffixes; single quotes prevent Bash expanding *. If one rule is missing, create only that rule. HTTP 503 is expected until targets are registered.

- [ ] Check existing services; initially only mb-ecs-service.

```bash
aws ecs list-services --cluster "$CLUSTER_NAME" --output table
```

- [ ] 124–125 service. Create users service.

```bash
aws ecs create-service --cluster "$CLUSTER_NAME" --service-name mb-users-service \
  --task-definition "$USERS_TASK" --launch-type EC2 --desired-count 1 \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_1,$SUBNET_2,$SUBNET_3],securityGroups=[$ECS_SG],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=$USERS_TG_ARN,containerName=mb-users-container,containerPort=3000" \
  --query 'service.{Name:serviceName,Status:status,Desired:desiredCount}' --output table
```

- [ ] 126–127 service. Create posts service.

```bash
aws ecs create-service --cluster "$CLUSTER_NAME" --service-name mb-posts-service \
  --task-definition "$POSTS_TASK" --launch-type EC2 --desired-count 1 \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_1,$SUBNET_2,$SUBNET_3],securityGroups=[$ECS_SG],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=$POSTS_TG_ARN,containerName=mb-posts-container,containerPort=3000" \
  --query 'service.{Name:serviceName,Status:status,Desired:desiredCount}' --output table
```

- [ ] 128–129 service. Create threads service.

```bash
aws ecs create-service --cluster "$CLUSTER_NAME" --service-name mb-threads-service \
  --task-definition "$THREADS_TASK" --launch-type EC2 --desired-count 1 \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_1,$SUBNET_2,$SUBNET_3],securityGroups=[$ECS_SG],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=$THREADS_TG_ARN,containerName=mb-threads-container,containerPort=3000" \
  --query 'service.{Name:serviceName,Status:status,Desired:desiredCount}' --output table
```

- [ ] Wait for deployment and verify all four services desired 1, running 1, pending 0.

```bash
aws ecs describe-services --cluster "$CLUSTER_NAME" --services mb-ecs-service mb-users-service mb-posts-service mb-threads-service --query 'services[].{Name:serviceName,Status:status,Desired:desiredCount,Running:runningCount,Pending:pendingCount}' --output table
aws ecs describe-services --cluster "$CLUSTER_NAME" --services mb-users-service mb-posts-service mb-threads-service --query 'services[].{Service:serviceName,Events:events[0:3].message}' --output json | jq .
```

If pending, wait about a minute and repeat read-only checks. Expect steady state, deployment completed, registered targets. Do not recreate services just because pending.

- [ ] Verify three healthy targets before cutover.

```bash
for SERVICE in users posts threads; do
  echo "===== $SERVICE ====="
  aws elbv2 describe-target-health --target-group-arn "$(aws elbv2 describe-target-groups --names "mb-${SERVICE}-target" --query 'TargetGroups[0].TargetGroupArn' --output text)" --query 'TargetHealthDescriptions[].{IP:Target.Id,Port:Target.Port,Health:TargetHealth.State}' --output table
done
```

### Complete migration — original steps 130–142

IMPORTANT: This section follows the original guide's console workflow; it was not verified in the 75/75 attempt. Do not skip it merely because the grader may pass without it. Verify users target is healthy before changing default routing. Keep monolith running until the new default works.

- [ ] 130. ECS console → Clusters → mb-ecs-cluster.
- [ ] 131. Services → select a service → view load balancer link.
- [ ] 132. On mb-load-balancer, Listeners and rules → HTTP:80.
- [ ] 133. Confirm three path rules and default forwarding to mb-target.
- [ ] 134. Select Default rule → Actions → Edit rule.
- [ ] 135. Routing actions → Forward to target groups.
- [ ] 136. Choose mb-users-target as the sole default destination (remove mb-target from the default action if shown).
- [ ] 137. Save changes. Verify the default rule forwards to users and the three path rules remain unchanged.

```bash
aws elbv2 describe-rules --listener-arn "$LISTENER_ARN" --query 'Rules[].{Priority:Priority,Target:Actions[].TargetGroupArn}' --output json
curl -fsS "http://$ALB_DNS/"; echo
curl -fsS "http://$ALB_DNS/api"; echo
```

Expected readiness messages. If they fail, do not scale down monolith; inspect the rule and users health.

- [ ] 138. Return to ECS → Clusters → mb-ecs-cluster.
- [ ] 139. Services → select mb-ecs-service → Update.
- [ ] 140. Set Desired tasks to 0.
- [ ] 141. Choose Update and wait until running tasks reach 0. Do not delete the service.
- [ ] 142. Return to cluster; verify monolith desired/running 0 and all three microservices desired/running 1.

```bash
aws ecs describe-services --cluster "$CLUSTER_NAME" --services mb-ecs-service mb-users-service mb-posts-service mb-threads-service --query 'services[].{Name:serviceName,Desired:desiredCount,Running:runningCount,Pending:pendingCount}' --output table
```

### 6.3 Validate final deployment

- [ ] 143. Open the ALB HTTP URL in a new browser tab.
- [ ] 144. Verify root readiness from users service.

```bash
curl -fsS "http://$ALB_DNS/"; echo
```

- [ ] 145. Verify API readiness from users service.
### Required college screenshot — Step 145

- [ ] Copy the current load balancer DNS name.
- [ ] Open a new browser tab.
- [ ] Enter http://LOAD_BALANCER_DNS/api
- [ ] Verify the message: API ready to receive requests
- [ ] Capture the screenshot with the URL visible.
- [ ] Save the screenshot as Step-145.png.
- [ ] Continue with the remaining endpoint tests.

```bash
curl -fsS "http://$ALB_DNS/api"; echo
```

- [ ] 146a. Verify users list.

```bash
curl -fsS "http://$ALB_DNS/api/users" | jq .
```

- [ ] 146b. Verify user 2 (Finn Alberts).

```bash
curl -fsS "http://$ALB_DNS/api/users/2" | jq .
```

- [ ] 146c. Verify threads list.

```bash
curl -fsS "http://$ALB_DNS/api/threads" | jq .
```

- [ ] 146d. Verify posts in thread 2 (three posts in supplied data).

```bash
curl -fsS "http://$ALB_DNS/api/posts/in-thread/2" | jq .
```

- [ ] 146e. Verify invalid path behavior.

```bash
curl -i "http://$ALB_DNS/xxx"
```

Guide expects Invalid request; supplied users server.js has no explicit /xxx handler, so a framework-generated 404 Not Found is plausible. Record actual status/body; do not change supplied code to force wording. This negative test and post-cutover tests were not executed in the prior validated attempt.

## Submit and finish

- [ ] Capture any college-required screenshots before ending lab; inspect for secrets.
- [ ] 147. In AWS Academy instructions choose Submit, confirm Yes.
- [ ] 148. Wait for grade; choose Grades if results do not appear. Resubmit after any corrections; latest submission counts.
- [ ] 149. Open Submission Report and verify all objectives (75/75 target). Save evidence privately.
- [ ] Complete any separate Canvas submission required by your course.
- [ ] 150. Choose End Lab, confirm Yes; verify successful end message. Do not end before evidence and grading are complete.

## Recovery and command learning reference

### If a terminal changes or variables disappear

Stay in Bash 2. Restore identity/registry/cluster variables from Task 3, networking from Task 4 discovery, task ARNs from describe-task-definition, and target ARNs from describe-target-groups. For existing ALB use these read-only lookups rather than rerunning create commands:

```bash
export AWS_PAGER=""
ALB_ARN=$(aws elbv2 describe-load-balancers --names mb-load-balancer --query 'LoadBalancers[0].LoadBalancerArn' --output text)
VPC_ID=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" --query 'LoadBalancers[0].VpcId' --output text)
LISTENER_ARN=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" --query 'Listeners[?Port==`80`].ListenerArn | [0]' --output text)
ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" --query 'LoadBalancers[0].DNSName' --output text)
MONOLITH_TG_ARN=$(aws elbv2 describe-target-groups --names mb-target --query 'TargetGroups[0].TargetGroupArn' --output text)
printf '%s\n' "$ALB_ARN" "$VPC_ID" "$LISTENER_ARN" "$ALB_DNS" "$MONOLITH_TG_ARN"
```

### If a service fails to stabilize

Use the actual service name (example users):

```bash
aws ecs describe-services --cluster "$CLUSTER_NAME" --services mb-users-service --query 'services[].{Deployments:deployments,Events:events[0:5].message}' --output json
aws elbv2 describe-target-health --target-group-arn "$USERS_TG_ARN" --output json
```

Pending may be normal. Placement errors may indicate CPU, memory or ENI capacity; inspect ECS cluster Infrastructure and service Events. Stopped tasks: ECS cluster → Tasks → filter Stopped → select task → inspect stopped reason and container reason. Image pull errors: verify ECR tag, execution role, EC2 network connectivity. Unhealthy targets: verify port 3000, root health path, SG and actual task state. Connection refused at ALB: verify listener HTTP 80, not 3000. HTTP 503: verify rule destination and registered healthy targets. Circuit breaker: inspect state first; guide suggests waiting and retrying, then ending/restarting if persistent; do not reset without understanding lost progress. No unauthorized permission changes.

### Understand the syntax

- aws SERVICE OPERATION: calls an AWS API; describe/list/get read state, create/register/update change state. A successful create response is not proof of readiness.
- --query: JMESPath selects fields from returned JSON; [0] selects first element, [] projects arrays, [?Port==`80`] filters. --output text is useful for capturing one value; table is for inspection; json for structured output.
- NAME=$(command): executes command and stores its stdout. No spaces around =. echo or printf displays values. ARN identifies an AWS resource; DNS is a hostname; URI identifies a repository/image; these are not interchangeable.
- "$VAR": expands a variable while preserving it as one argument. ${VAR:?message} refuses expansion if unset or empty. Backslash at end of line continues a command; no trailing spaces after it.
- |: passes stdout to next command; jq . pretty-prints JSON. A pipeline can hide an earlier command failure, so inspect errors and expected output rather than trusting formatting alone.
- docker build -t NAME .: builds image from current directory. docker tag adds a name; docker push uploads layers to remote ECR. latest is a mutable tag, digest identifies content.
- ECS task definition is a revisioned blueprint; task is a running instance; service maintains desired count; cluster provides capacity. ALB listener accepts requests, rule chooses target group, target group tracks healthy task IPs.
- wait services-stable and wait load-balancer-available poll state; they may take minutes. If interrupted, check actual state before retrying.

## Audit and references

Original guide: Guided Lab: Breaking a Monolithic Node.js Application into Microservices, 14 pages (2025). Numbering repeats 7/8 and skips 26. Every numbered range through 150 is represented; repeated console copy/navigation steps are grouped by their equivalent CLI operation. Source review identified the erroneous users-image wording in monolith step 56 and the invalid-path wording uncertainty. No lab source code changes. Prior 75/75 was user-reported, not independently retrieved from grader. New interactive ID capture, dynamic task ARN capture, and final console cutover have not been replay-tested. Bash syntax reviewed locally; no live AWS access from authoring environment. Current AWS console behavior is based on observed December 2 session, not a fresh documentation check.

Official reference entry points (for further study):
- https://docs.aws.amazon.com/cli/latest/reference/ecs/
- https://docs.aws.amazon.com/cli/latest/reference/elbv2/
- https://docs.aws.amazon.com/cli/latest/reference/ecr/
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html
- https://docs.docker.com/reference/cli/docker/
