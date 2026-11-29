# 💬 ops-help Slack Assistant: AWS Error Answers in a Thread (n8n + Amazon Nova Lite on Bedrock)

> Someone pastes an AWS error in Slack. Within seconds, a bot replies **in the same thread**: what the error means, the likely cause, and what to check next. **No server written.**

![AWS](https://img.shields.io/badge/AWS-Bedrock%20Nova%20Lite-FF9900?logo=amazonaws&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71)
![Slack](https://img.shields.io/badge/Slack-app%20ops--help--bot-4A154B?logo=slack&logoColor=white)
![Region](https://img.shields.io/badge/Region-eu--west--2-blue)
![Built with](https://img.shields.io/badge/Built%20with-Cloudboosta-purple)

![Architecture](architecture)

![Architecture](n8n)

---

## 📌 The problem

Harbourline Freight's engineers share one Slack channel, `#ops-help`, for AWS problems. Someone pastes an error, and a busy senior engineer explains it, again and again: `AccessDenied`, `ThrottlingException`, `Task timed out`.

The team lead wants a **first answer within seconds**: what the error means, the likely cause, and the next two or three things to check. It must **stay in the thread**, so the whole team learns from it.

## 💡 The solution

| Piece | What it does |
|---|---|
| **Slack app `ops-help-bot`** | Hears only messages that mention it (event `app_mention`) |
| **n8n workflow `ops-help-assistant`** | Cleans the question, asks the model, formats the answer, replies in the thread |
| **Amazon Nova Lite on Amazon Bedrock** | Writes the answer, following a system prompt that sets its shape |
| **IAM user `n8n-ops-help-bot`** | The only AWS identity n8n uses, allowed to call **one model in London** |

> 💡 **Plain English:** n8n is a tool that links apps together in a visual editor. Instead of writing a server to receive Slack messages and call Bedrock, you draw the steps.

## 🔄 How one question travels

1. An engineer pastes an AWS error and mentions `@ops-help-bot` in `#ops-help`
2. Slack sends the event to the workflow's **production URL**, signed. n8n checks the signature before trusting it
3. A Code step cleans the question
4. A Basic LLM Chain sends it, with the system prompt, to Nova Lite in `eu-west-2`
5. A second Code step formats the answer for Slack
6. **Send a message** posts it as a reply under the original message

---

## 🧰 Tech stack

| Layer | Tool | Purpose |
|---|---|---|
| Chat | Slack app (4 scopes + `app_mention` event) | Hears mentions, posts replies |
| Automation | n8n | Visual workflow, no server |
| Model | Amazon Nova Lite in Amazon Bedrock (Europe, London) | Writes the answer |
| Access | AWS IAM user with a one-model policy | Least privilege for n8n |

---

## 🚀 Step-by-step setup

> **Prerequisites:** an AWS account with Bedrock model access to **Amazon Nova Lite** in `eu-west-2`, a Slack workspace you can add apps to, and an n8n account (cloud trial is fine).

### Step 1: Turn on Nova Lite in London

In the Bedrock console (Europe London), request or confirm access to **Amazon Nova Lite**.

> ✅ **Checkpoint:** Nova Lite shows as available in `eu-west-2`, and a test prompt in the Bedrock playground gets an answer.

### Step 2: Create the IAM user that can call only that model

In plain English: if this access key ever leaks, it should be able to do almost nothing else.

| Setting | Value |
|---|---|
| User name | `n8n-ops-help-bot` |
| Permission | Allow `bedrock:InvokeModel` on **the Nova Lite model only** |
| Region | `eu-west-2` |
| Credentials | One access key for n8n |

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "bedrock:InvokeModel",
    "Resource": "<the Nova Lite model ARN your lab gives you>"
  }]
}
```

> ⚠️ **Never commit the access key.** Paste it only into n8n's credential screen. If your lab uses a cross-Region inference profile, the policy also needs that profile's ARN. Follow your lab's exact resource list.

> ✅ **Checkpoint:** the user has exactly one policy and no console password.

### Step 3: Create the Slack app `ops-help-bot`

| Setting | Value |
|---|---|
| App name | `ops-help-bot` |
| Bot scopes | The **four** scopes your lab lists (for example reading mentions and posting messages) |
| Event subscription | `app_mention` only |
| Request URL | The n8n **production** URL (set in Step 5) |

Install the app to your workspace, copy the **bot token** into n8n, then **add the bot to `#ops-help`**.

> ✅ **Checkpoint:** Slack shows *"ops-help-bot was added to #ops-help"*.

> 💡 Only a message that **mentions the bot** makes Slack send an event. Everything else in the channel is ignored.

### Step 4: Build the n8n workflow `ops-help-assistant`

| Node | Type | Job |
|---|---|---|
| Slack Trigger | Slack Trigger | Receives the `app_mention` event |
| Code in JavaScript | Code | Cleans the question (removes the bot mention) |
| Basic LLM Chain | Basic LLM Chain | Sends the question with the system prompt |
| AWS Bedrock Chat Model | Model sub-node | Amazon Nova Lite in `eu-west-2`, using the IAM credentials |
| Code in JavaScript1 | Code | Formats the answer for Slack |
| Send a message | Slack | Posts as a **reply in the same thread** |

**System prompt** (paste into Prompt 1 of the Basic LLM Chain):

```text
You are the #ops-help assistant for an AWS operations team. The user pastes an AWS error message or asks an AWS question. Reply in under 150 words, in plain text (never inside a code block), using exactly this layout:

*What it means:* one sentence that names the AWS service the error comes from.
*Likely cause:*
• one or two short bullets
*Check next:*
1. two or three numbered checks, each naming the exact console page or AWS CLI command

Known error signatures: "Task timed out after N seconds" comes from AWS Lambda. "CannotPullContainerError" comes from Amazon ECS pulling an image from Amazon ECR. "ThrottlingException" on InvokeModel comes from Amazon Bedrock quotas. "ExpiredToken" means temporary credentials from AWS STS have expired.

If you are not sure, say so. Never ask for passwords, access keys or account IDs.
```

> 💡 **Why each rule is there:**
> - *Under 150 words, exact layout* → every answer is quick to scan
> - *Never inside a code block* → Slack shows it as normal text
> - *Known error signatures* → stops the model blaming the wrong service
> - *If you are not sure, say so* → honesty over a confident guess
> - *Never ask for passwords, keys or account IDs* → safe by design

### Step 5: Publish the workflow and connect Slack

1. **Publish** the workflow in n8n (the workflow shows *Published*, for example *v1 first release*)
2. Copy the Slack Trigger's **production URL** (not the test URL)
3. Paste it as the **Request URL** in the Slack app's Event Subscriptions

> ✅ **Checkpoint:** Slack shows the Request URL as verified.

### Step 6: Post a real error and read the answer

In `#ops-help`, type `@ops-help-bot`, pick the bot, paste the error and press Enter:

```text
An error occurred (AccessDenied) when calling the GetObject operation: Access Denied
```

> ✅ **Checkpoint:** within a few seconds a reply appears **in a thread** with **What it means** (Amazon S3), **Likely cause** (IAM permissions, bucket policy or ACLs) and **Check next** (numbered checks).

### Step 7: Look inside the run

In n8n open `ops-help-assistant`, click **Executions**, open the newest run, then double-click the first Code node and look at its output fields.

> 💡 The Slack reply only shows the answer. The execution shows what **each node** did, so you can see the cleaning code at work.

> ✅ **Checkpoint:** every node has a green tick, and runs finish in about 3 seconds.

### Step 8: Test five different errors

One good answer is not proof. A prompt that works for one example can fail on others, so test a small set every time you change the prompt.

| # | Error to paste (one message at a time) | Right service the answer should name |
|---|---|---|
| 1 | `An error occurred (AccessDenied) when calling the GetObject operation: Access Denied` | Amazon S3 |
| 2 | `An error occurred (ThrottlingException) when calling the InvokeModel operation: Too many requests, please wait before trying again.` | Amazon Bedrock quotas |
| 3 | `An error occurred (ExpiredToken) when calling the ListBuckets operation: The provided token has expired.` | AWS STS temporary credentials |
| 4 | `Task timed out after 3.00 seconds` | AWS Lambda |
| 5 | `CannotPullContainerError: pull image manifest has been retried 5 time(s): failed to resolve ref 123456789012.dkr.ecr.eu-west-2.amazonaws.com/web:latest: not found` | Amazon ECS pulling from Amazon ECR |

For each answer check two things:
- ✅ It names the **right service**
- ✅ It keeps the **three-part layout** (What it means, Likely cause, Check next)

**If an answer fails:** open the Basic LLM Chain, open the large editor of Prompt 1, add **one sentence** for that error to the *Known error signatures* line, publish again and post the same error again.

> 💡 **Lesson:** small, exact prompt changes fix problems. Testing again proves the fix worked.

> 📌 Wording of answers can differ slightly each time you ask the same question. Judge the **service named and the layout**, not word-for-word text.

### Step 9: Clean up

Deactivate or unpublish the workflow, remove the bot from the channel, and **delete the IAM access key** (and the user) when you finish.

---

## 🛡️ Security recap

| Layer | Protection |
|---|---|
| Slack to n8n | Each request is signed, and n8n checks the signature |
| Slack app | Hears only `app_mention`, with four scopes |
| AWS access | IAM user limited to one model in `eu-west-2` |
| Data location | Question and answer stay in Europe (London) |
| Prompt | Never asks for passwords, keys or account IDs |

## 🗂️ Suggested repo structure

```
ops-help-assistant/
├── README.md
├── architecture.svg
├── n8n/ops-help-assistant.json     # exported workflow (remove credentials first)
├── prompts/system-prompt.txt
├── iam/n8n-ops-help-bot-policy.json
├── tests/five-errors.md
└── docs/screenshots/
```

## 🔮 Next steps

- Add a sixth and seventh error from your own team's real incidents
- Ask for the AWS CloudWatch log group and region in the answer's "Check next"
- Add a thumbs-up and thumbs-down reaction to measure which answers help
- Add a guardrail in Bedrock for extra safety on what the bot may answer

---

## 🎓 About

Built as part of the **Cloudboosta Academy** AI on AWS course.
**Emmanuel Ekwonu**: Cloud / DevOps / SRE engineer.

`#LearningWithCloudboosta` `#AmazonBedrock` `#n8n` `#Slack` `#AWS`
