# AWS-Cost-Optimizer

A Python-based cloud cost optimization tool that analyzes AWS resources to identify idle instances and over-provisioned infrastructure, helping reduce unnecessary cloud spending.

This project leverages AWS services like CloudWatch, EC2, DynamoDB, and Compute Optimizer to provide actionable cost-saving recommendations.

Features

1. Idle EC2 Detection : Identifies EC2 instances with low CPU utilization (<5%). Suggests stopping or terminating unused resources.

2. Compute Optimizer Integration : Fetches AWS recommendations for over-provisioned instances.
Suggests right-sizing for better cost efficiency

3. CloudWatch Metrics Analysis : Analyzes CPU usage over the last 7 days. Provides data-driven insights

4. DynamoDB Storage : Stores optimization findings. Tracks issues and recommendations

5. Serverless Execution : Designed to run as an AWS Lambda function

How It Works

1. Fetch all running EC2 instances

2. Retrieve CPU utilization from CloudWatch (last 7 days)

3. Detect idle instances based on usage threshold

4. Fetch Compute Optimizer recommendations

5. Store results in DynamoDB

Use Cases

1. Reduce AWS monthly bill 

2. Identify unused infrastructure

3. Improve resource efficiency

4. Support FinOps practices