<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Security Monitoring System

**Project Link:** [View Project](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585)

**Author:** Nii OB

---

![](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_reghtjy)

## Introducing Today's Project!

In this project, I will demonstrate how to set up a monitoring system using CloudTrail, CloudWatch and SNS!. I'm doing this project to better my understanding of how security and monitoring services in AWS work, plus have a working system that actually sends me emails in real time when suspicious behaviour happens.

### ✍️ What are we doing in this step?

In this step, I will set up a secret in Secrets Manager. This is what I want to protect/ monitor access to.  I want to monitor access to this project across the rest of this project.

### Tools and concepts

Services I used were CloudTrail, CloudWatch, Secrets Manager, and SNS. Key concepts I learnt include secrets storing, CloudWatch vs CloudTrail, notifications and different kinds of endpoints, and creating CloudWatch filters and alarms.

### Project reflection

This project took me approximately 2 hours. The most challenging part was troubleshooting why the email was not coming through. It was most rewarding to finally see the emails come through and to compare CloudWatch and CloudTrail.

### ❤️ Thanks for doing this project!

I did this project today to tie together the knowledge from all 3 earlier projects in the cloud security section of the Nextwork Cloud Engineer Roadmap to better grasp cloud security and monitoring. Very good experience as it beautifully aligns with my SOC background!

## Create a Secret

Secrets Manager is an AWS' security service for storing secrets (database credentials, API keys, account IDs, etc) and anything that is sensitive info that would cause trouble if leaked and shouldn't be lying around in code.

To set up for my project, I created a secret called. TopSecretInfo in Secrets Manager that contains 2 of my biggest hot takes. The secret contains 2 strings that mentioned that 'I wish rice was a protein' and 'Meat salad is the best salad!'.

### ✍️ What are we doing in this step?

In this step, I will set up CloudTrail to track events that happen in my account. This will help me catch logs of when, who and how someone accesses/ opens a secret.

![Create a Secret](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_o5p6q7r8)

## Set Up CloudTrail

CloudTrail is a monitoring service used to track events and activities in an AWS account. These logs are very helpful for security (detecting suspicious activity), compliance (proving that the rules are being followed for something), and investigation/ troubleshooting (identifying what happened/changed if something were to break.

CloudTrail events include types like Management, Data, Insights, and Network events. In this project, I set up my trail to track Management events because accessing a secret falls into that category. It is not a data event (which captures high-volume actions performed on resources) because all Management events are free to track (and AWS allows for free security operations events tracking).

### Read vs Write Activity

Read API activity involves accessing, reading and opening a resource. Write API activity involves creating, deleting, updating a resource. For this project, I ticked both to better understand both types of activities, even though I only needed the write activity (accessing a secret is considered a Write activity because of its importance).

### ✍️ What are we doing in this step?

In this step, I will verify what I just set up in the first 2 steps. Can CloudTrail detect when the secret is accessed from Secrets Manager? Let's find out!

## Verifying CloudTrail

I retrieved the secret in two ways: First through the Secrets Manager console, where I could just easily select the "Retrieve secret value" button, and second, using the AWS CLI to run a \`get-secret-value\` command in CloudShell

To analyze my CloudTrail events (to see the event where I accessed my secret value), I visited the Events History page in CloudTrail. I found that there was a GetSecretValue event tracked regardless of whether I did it over the CLI or over the console. This tells me that CloudTrail can definitely see and track when I open my Secrets Manager Key.

### ✍️ What are we doing in this step?

In this step, I will start using CloudWatch. This will help me with doing deeper analysis with my logs and creating metrics to track how many times an event happens.

![Verifying CloudTrail](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_s8t9u0v1)

## CloudWatch Metrics

CloudWatch Logs is a monitoring service that brings together logs  from other AWS services including CloudTrial, to help analyse and create alarms. It's important for monitoring because I get to create insights and get alerted based on events happening in my account.

CloudTrail's Event History is useful for quickly getting access to/ reading (management) events that happened in the last 90 days, while CloudWatch Logs are better for combining and analysing logs from different sources, storing and accessing logs for longer than 90 days, and advanced filtering.

A CloudWatch metric is specific way to track or count events in a log group. When setting up a metric, the metric value represents how an event is incremented or 'counted' when it passes the filters. In my case I want to increment my value by 1 whenever the secret value is accessed. Default value is used when the event being tracked does not occur.

### ✍️ What are we doing in this step?

In this step, I will set up CloudWatch alarm and an SNS topic. The CloudWatch alarm goes off (detects when something goes wrong or exceeds a defined threshold), whereas SNS notifies/ TELLS when something's gone wrong.

![CloudWatch Metrics](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_a9b0c1d2)

## CloudWatch Alarm

A CloudWatch alarm is a feature and alert system designed to go off (indicate) when certain conditions have been met in a log group. I set my CloudWatch alarm threshold to be about how many times the GetSecretValue event happens in a 5 min period. So the alarm will trigger when the average number of times is above 1.

I created an SNS topic along the way. An SNS topic is like a newsletter or broadcast channel that emails, phone numbers, functions, apps can subscribe to, so they get notified when SNS has a new update to share. My SNS topic is set up to send me an email when my secret gets accessed.

AWS requires email confirmation because it would not automatically start emailing addresses subscribed to an SNS topic. This helps prevent any unwanted subscriptions for recipients.

### ✍️ What are we doing in this step?

In this step, I will test my entire monitoring set up by accessing my secret one more time, then verifying whether I get an email about it.

![CloudWatch Alarm](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_fsdghstt)

## Troubleshooting Notification Errors

To test my monitoring system, I opened and accessed my secrets again. The results weren't successful. I didn't get any email or notification about my secret being accessed.

When troubleshooting the notification issues, I investigated every single part of my monitoring system. I investigated whether CloudTrail was picking up on events happening when I accessed my secret, whether CloudTrail was sending logs to CloudWatch, whether the filter was accidentally rejecting the correct events, whether the alarm gets triggered and whether the triggering of the alarm sent an email.

I initially didn't receive an email before because CloudWatch was configured to use the wrong threshold. The key solution was to switch from calculating the AVERAGE number of times the secret was accessed, it should've been the SUM.

## Success!

To validate that my monitoring system can successfully detect an alert when my secret is accessed, I checked my secret's value one more time. I received an email within a minute of my event happening. My alarm in CloudWatch is also in "in alarm" state.

![Success!](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_ageraergearge)

## Comparing CloudWatch with CloudTrail Notifications

In a project extension, I enabled SNS notification delivery in CloudTrail because this lets me evaluate CloudTrail vs CloudWatch for notifying me about events like my secret getting accessed.

After enabling CloudTrail SNS notifications, my inbox was very quickly filled with new emails from SNS (as it was notified by CloudTrail). In terms of the usefulness of these emails, I thought it was a bit much, as I was receiving LOTS of emails and they didn't really reveal or show what was happening in terms of management events that occurred. \
I nly see that new logs have been stored in my bucket.

![Comparing CloudWatch with CloudTrail Notifications](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_d7e8f9g0)
