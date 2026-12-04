# 7. What I would do differently

Six years on one platform is long enough to see your own decisions age. These are the four I would change, with the one that matters most first.

## I reviewed every change myself, until the end

For six years no change reached production without my review. It kept the numbers right, and I am not sorry about the standard.

I am sorry about who held it. With three engineers on the team, I was the only gate. Every change waited for me, and a large part of how the platform worked lived in my head.

Today I would write the review rules down in the first year, the way I now write them in a project instructions file, and hand the review of whole areas to the engineers one by one. I would still read the changes that touch money, access, or a metric definition. The rest would not need me, and the platform would not depend on one person being available.

## I let the number of engines grow

At different points the platform ran Qlik, Snowflake, Databricks, Athena, Microsoft Fabric, and Azure Synapse. Each one arrived for a reason that made sense for one site or one business unit at the time.

I solved the consequence with engineering: an open table format so every engine could read the same gold layer. That worked. But I treated each new engine as a requirement to absorb, and I should have treated it as a cost to argue about.

Today I would put a number in front of the sponsors earlier: what each additional engine costs per year in licenses, in pipelines kept twice, and in people who know it. Some of those engines would still have been the right call. Fewer of them would have been.

## The contract with the ERP owner came after the pain

The ERP changed its tables about once a month, and for too long I repaired the pipelines after each change. The data contract with the ERP owner, where a change is announced before it ships, came after many of those repairs.

Today that conversation happens in the first months, before the first break. It costs one meeting. I paid for it many times over in hours of repair before I asked for it.

## Event driven loads had no place for failures to wait

The event driven loads had idempotency and retries, so an event processed twice did no harm and a short failure fixed itself. What they did not have was a dead letter queue. An event that kept failing had nowhere to wait for a person, and finding it depended on someone noticing.

Today a dead letter queue with an alert goes in on the first day. It is a small piece, and without it reliability depends on attention.

## What these have in common

None of them is a wrong technology. In each case I carried something myself that should have been a rule, an agreement, or a number in front of someone else. That is the main thing six years taught me: an architect's job includes making sure the platform does not need the architect.
