1. Create an SNS Topic and Email Subscription
Go to AWS Console → SNS → Topics.
Click Create topic.
Type: Standard
Name: ec2-state-change
After creation, open the topic and click Create subscription.
Protocol: Email
Endpoint: Your email address
Check your email and confirm the subscription.


2. Create an EventBridge Rule
Go to AWS Console → EventBridge → Rules.

Click Create rule.

Name: ec2-state-change-rule
Description: (optional)
Define pattern:

Event source: AWS events or EventBridge schema
Event pattern: Custom pattern

Paste Event.json

(Replace i-xxxxxxxxxxxxxxxxx with your EC2 instance ID)

Select Target:

Target type: SNS topic
Choose your ec2-state-change topic
Attach Policy.json & create.

3. Test the Setup
Go to EC2 Console.
Start, stop, or reboot the specified EC2 instance.
Check your email for notifications from SNS.
