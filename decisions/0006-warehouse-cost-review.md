# 6. Review every warehouse against a business reason

## The situation

Several Snowflake warehouses had been created by other people for different projects over the years, and they were still there, running.

## How I found it

Three sources, read together: the account usage views, the invoice, and the alerts from the resource monitors. The pattern was plain once the three sat side by side. Warehouses were running around the clock with no business reason to be on at night or on weekends.

## What was on the table

Rely on the resource monitors to cap the spending. Or go through every warehouse and ask what it was for.

## What I chose

Every warehouse, one by one. For each: who uses it, at what hours, and for which workload. Then its configuration was set from the answers.

A cap stops the spending and can also stop work that someone needs. The monitors stayed as a safety net. The review was the fix.

## What it cost

Time, and a conversation for every warehouse to find out who depended on it.

## What it bought

Spend on the reviewed warehouses fell 70 percent, and the total bill came down with it.

## What I take from it

Cost on a cloud platform is rarely a pricing problem. It is compute that nobody owns. A warehouse should have an owner and a written reason from the day it is created.
