# 5. Put access in the data, by manager

## The situation

The platform held HR, payroll, and finance data for more than 5,000 employees. Twenty departments used it. A manager should see their own people and cost centers, and nothing else. The salary of a colleague is the kind of mistake you only make once.

## What was on the table

Control access in each report: a filtered copy per manager, or security rules inside each dashboard. Or control access in the data itself, once, below every report.

## What I chose

Access in the data. In Snowflake, row access policies scoped by manager, masking policies on personal columns, and roles organized by cost center and domain. One pipeline and one table serve every manager, and each one sees their own slice whatever tool they open.

## What it cost

The policies depend on a clean answer to "who manages whom", and that hierarchy has to be kept current like any other data.

It also makes testing harder. A number that is right for one manager and invisible to another has to be tested as each of them.

## What it bought

A new report needed no security work. A new tool needed none either. When agents arrived years later, they inherited the same rule: the agent sees what the person asking may see, because the restriction sits below it.

## What I take from it

Security written into each report is a promise that every future report remembers the rule. Security in the data is the rule.
