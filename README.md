# Six years running one data platform

This repository has no code. It is the account of a data platform I built and ran from November 2019 to October 2025 for a diversified industrial group: corrugated packaging, wood, forestry, and power generation, with more than 5,000 employees on six sites in three countries.

The code belongs to the company and stays private. What I can share is how the platform grew, the decisions that shaped it, and what each one cost. The company is not named. The numbers are the ones I measured there.

I wrote it for two readers. If you are hiring an architect, the decision records show how I think when the options are all imperfect. If you are building a platform, some of this may save you a month.

## Where it started and where it ended

The first area I worked with ran on a spreadsheet. Four weeks after I started, the first delivery went live: forest inventory, for the operations manager and his supervisor. They dropped the spreadsheet and ran the operation from the dashboards. That first delivery mattered more than any architecture diagram, because it bought the trust to do the next one.

Six years later:

| | At the end |
|---|---|
| Source systems integrated | 50+ |
| People using it every day | 300+, in 20 departments |
| Business subjects modeled | 80+ |
| Largest table | 600M+ rows: one row per employee per day, from hire date to today |
| Orders tracked for on time in full | 3,000+ dispatched per day |
| Team | 3 engineers, with me accountable for the platform |
| Sponsors | The CEO and the CFO |

None of the 20 departments reported to me. Each one adopted the platform because the one before it had a result to show.

## How it grew

```mermaid
flowchart LR
    a[2019<br/>Qlik on premises<br/>first delivery in 4 weeks] --> b[2021<br/>Snowflake on two sites<br/>moved in planned steps<br/>reports kept running]
    b --> c[2021<br/>Databricks on AWS<br/>for one site, the forestry operation]
    c --> d[2023<br/>Microsoft Fabric<br/>on premises sources through<br/>a self hosted runtime]
    d --> e[2024 to 2025<br/>Unity Catalog, Azure,<br/>agents on governed data]
```

The platform changed engines more than once and was never switched off to do it. Every move followed the same pattern: build the new path beside the old one, reconcile the two until the numbers match, cut over one subject at a time, keep the old path until nobody asks for it.

By the end the pieces were:

- **Ingestion.** Change data capture from the ERP and operational systems, files landing in object storage, REST APIs, and event driven loads with idempotency and retries.
- **Storage and compute.** Snowflake on two sites, for the warehouse and for sharing data with partners. Databricks on one site, the forestry operation. Athena for one solution of the biomass and pine forest unit. Microsoft Fabric for the packaging plant and forestry reporting. Apache Iceberg as the table format of the gold layer, read by all three query engines.
- **Modeling.** dbt models from bronze to gold with tests and contracts, a semantic layer for metrics such as on time in full, and Data Vault across the 80+ business subjects.
- **Access.** Roles by cost center and domain, masking on personal data, and row access by manager, so one pipeline served every manager at their own scope.
- **Consumption.** Qlik and Power BI, and later agents that answered in plain language from the same definitions.

## The decisions

Each record is one page: the situation, what was on the table, what I chose, and what it cost. The last one is about what I would change.

| # | Decision | Why it is here |
|---|---|---|
| 1 | [Deliver something real in four weeks](decisions/0001-first-delivery-in-four-weeks.md) | How a platform earns the right to exist |
| 2 | [Run old and new in parallel before any cutover](decisions/0002-parallel-run-before-cutover.md) | How to migrate while people are using it |
| 3 | [One open table format for the gold layer](decisions/0003-iceberg-for-the-gold-layer.md) | How to stop paying for every engine change |
| 4 | [Write the definition before building the agent](decisions/0004-definition-before-the-agent.md) | Why AI on data is a definitions problem |
| 5 | [Put access in the data, by manager](decisions/0005-access-by-manager-in-the-data.md) | How one pipeline serves 20 departments |
| 6 | [Review every warehouse against a business reason](decisions/0006-warehouse-cost-review.md) | How 70 percent of a cost disappeared |
| 7 | [What I would do differently](decisions/0007-what-i-would-do-differently.md) | The four decisions I would change today |

## Results the business measured

These were measured against the process each delivery replaced:

- Stockouts down 17 percent, from the on time in full metric at invoice grain.
- HR answers in under a minute where they took three to four days, from an agent over more than 2,000 HR documents that handled 200+ questions a week.
- Dock scheduling for 20 docks, fed by six sources, about 90 percent faster.
- Order delays down 35 percent, from a predictive maintenance model on a fleet of 40 machines that was right 89 percent of the time, checked against the maintenance records the team kept by hand.
- Spend on the reviewed Snowflake warehouses down 70 percent.

## Why I left

The contract came up for renewal and I chose not to renew. Six years is a long run on one platform, and I wanted to build the next one.

## About me

Cicero Meschke, Orlando, FL. [linkedin.com/in/cicerovm](https://www.linkedin.com/in/cicerovm). Working samples of how I build are on [my profile](https://github.com/cicerao).
