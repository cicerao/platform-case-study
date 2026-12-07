# 4. Write the definition before building the agent

## The situation

HR received the same questions over and over, and an answer took three to four days, because someone had to find the right document among more than 2,000 and read it. An agent that could search the documents and query the HR numbers was an obvious thing to build.

The first test question was "what is our headcount?" Two departments already had an answer, and the answers were different.

Operations counted everyone on the shift schedule, including people who never clocked in. HR counted from the time clock. Both numbers came from a system. Both were right by their own rule.

## What was on the table

Build the agent and let it answer from whichever table it found. Or settle the definition first and make the agent incapable of using any other.

## What I chose

The definition first. The time clock definition won, for a reason nobody could argue with: payroll pays against it.

Then I wrote it into the semantic model: the rule that a person counts when they clocked in, the synonyms people use for headcount, and a verified query the agent has to follow. The agent ran on Snowflake Cortex, with one tool for the metrics and one for searching the documents.

## What it cost

Time spent in meetings before any model answered anything. From outside, an AI project that is busy agreeing on a definition looks like it is not moving.

## What it bought

An agent that gave the same headcount as the payroll report, every time. It handled more than 200 questions a week, and an answer took under a minute.

One question shows the difference. A manager asked HR for the full history of an employee with more than 20 years at the company, every change of role and of salary, for an audit and a salary review before a promotion. That used to take weeks, and part of the answer was a guess. The agent told the whole story in minutes.

It started with more than 20 people in HR. Forestry was the second area to ask for one. Nobody planned that rollout. One person showed another.

## What I take from it

The hard part was never the agent. It was agreeing what headcount means. Every assistant I have built since starts with the definitions and their owners, and with a set of questions whose right answers are known before the model sees them. The [field-analytics-assistant](https://github.com/cicerao/field-analytics-assistant) repository is that idea in small scale.
