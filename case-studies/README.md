# Engineering Problem-Solving: Case Studies

I have approximately seven years of Java development experience and regularly use AI coding assistants to accelerate development and explore implementation approaches.

I do not consider writing code without AI a meaningful differentiator. What matters is how an engineer understands a problem, makes technical decisions, validates the outcome, and takes responsibility for the consequences.

The following case studies describe my contributions to two different modernization efforts at UnitedHealth Group (UHG). Each document covers the project context, the problems addressed, my individual contribution, the validation performed, and the limitations I recognise.

## Case studies

### 1. Historical ETL Modernization
**Project:** UHG Consumer Engineering

A historical data reload involving approximately two years of data and roughly two billion records, moving through Databricks, Kafka, PostgreSQL, and Adobe Experience Platform (AEP).

[Read the Historical ETL Modernization case study](./Historical_ETL_modernization.md)

### 2. Legacy Reporting Application Modernization
**Project:** UHG Optum Rx

Modernization of approximately 50 legacy reports using Java 21, Spring Boot, Spring Batch, Azure SQL, and Azure Blob Storage. The case study covers framework selection, report generation, file handling, and execution concerns.

[Read the Legacy Reporting Application Modernization case study](./Legacy_reporting_application_modernization.md)

## What these case studies demonstrate

Across these projects, I aim to show how I approach engineering work:

1. **Understand the existing system before changing it.** Both projects involved inherited systems, existing workflows, and constraints that had to be respected.
2. **Make decisions based on the problem.** I evaluated implementation approaches and used established technologies where they fit the requirements, rather than treating a particular framework or technique as an achievement by itself.
3. **Validate behaviour, not just code.** I used available logs, output comparisons, and operational checks to assess whether the changes behaved as expected.
4. **Consider failure and recovery.** I paid attention to processing state, output delivery, retries, and the limitations of the recovery mechanisms implemented.
5. **Be clear about ownership and limitations.** I distinguish my contributions from inherited architecture, work owned by other teams, and improvements that were considered but not completed.

## Working with AI-assisted development

I use AI tools as development aids for exploring options and accelerating implementation. I still evaluate suggestions against the system's requirements, verify the resulting behaviour, and take responsibility for the changes I make.

I do not claim that the techniques described here are novel or that I independently designed every part of the underlying platforms. The purpose of these case studies is to show how I applied engineering judgement within real project constraints, what I validated, and where the solutions had limitations.
