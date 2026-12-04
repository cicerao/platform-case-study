# 2. Run old and new in parallel before any cutover

## The situation

The forestry operation had its ingestion and transformation jobs on AWS Glue. The company decided to move them to Databricks, and the reason was cost. The decision to move was not mine. How to move without breaking what people used every morning was.

The pushback was reasonable. The jobs worked. People were afraid of a migration that would break numbers they trusted, and they had every right to be.

## What was on the table

Rewrite the jobs, test them, and switch on a chosen date. Or run both paths side by side on the same sources and switch only when the outputs agreed.

## What I chose

Parallel run with reconciliation. I rewrote the Glue jobs in PySpark on Databricks, more than 30 of them, and each one ran beside its original. A reconciliation compared the two outputs on every run. A job was cut over only after its numbers matched, and the old job stayed available as the way back.

I reviewed every change myself until the end.

## What it cost

Two paths running at once for the length of the overlap, on a migration whose reason was cost. And patience, because a migration done well delivers nothing new that a user can see.

## What went wrong

After the cutover one job failed now and then. It failed on the connection to its source, a timeout that came and went. I rebuilt the job and kept it under watch until it had run clean for long enough. Parallel running catches wrong numbers. It does not catch a failure that only shows up once a week.

## What it bought

The fear went away because of evidence. The old number and the new number sat side by side, and nobody had to take my word for it.

## What I take from it

The same pattern carried every later move: from Qlik on premises to Snowflake in planned steps while reports kept running, and from on premises sources to Microsoft Fabric with the platform in production the whole time. Build beside, reconcile, cut one subject at a time, keep the way back open.
