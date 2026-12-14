# Engineering Problem-Solving in the Age of Generative AI

I have approximately seven years of Java development experience and regularly use AI coding assistants to accelerate development and explore implementation approaches.

I don't believe writing code without AI is a meaningful differentiator anymore. What matters is how an engineer understands a problem, makes technical decisions, validates the outcome, and takes responsibility for the consequences.

The following example illustrates my approach through a large historical ETL project and Legacy reporting application modernization project at UnitedHealth Group (UHG).

---

## Project: UHG Consumer Engineering
[Historical ETL modernization](./case-studies/Historical_ETL_modernization.md)

---

## Project: UHG Optum Rx
[Legacy reporting application modernization](./case-studies/Legacy_reporting_application_modernization.md)

---

## What this example demonstrates about my problem-solving

I do not consider the individual techniques in this project unique. Batching, caching, Kafka partitioning, bulk database writes, and checkpointing are established engineering practices. AI tools can help developers implement them.

The evidence I would ask a reviewer to evaluate is how I applied those techniques to a real operational problem:

1. **I investigated before optimising.** I used processing logs and observed throughput to identify that downstream processing, rather than Databricks extraction, was the significant bottleneck.
2. **I considered the whole processing path.** I changed the batch flow across all three applications rather than optimising one stage in isolation.
3. **I considered correctness alongside performance.** I used controlled stage execution and intermediate checks because a faster pipeline would not be useful if records were lost or could not be reconciled.
4. **I responded to discrepancies.** When PostgreSQL and AEP outputs did not match expectations, I investigated the output handling and changed how the corresponding database and JSON writes were coordinated.
5. **I considered recovery.** I introduced checkpoint tracking and acknowledgement behaviour intended to support retries and restarts.
6. **I recognise the limits of my implementation.** I do not claim exactly-once processing, atomic writes across destinations, or a quantified performance improvement that I cannot substantiate.

## Why consider me when AI-assisted developers can produce similar code?

I would not ask an interviewer to choose me because I can write code that AI cannot generate. That would be an increasingly difficult claim to defend.

I would ask to be evaluated on whether I can take responsibility for the engineering outcome around that code.

In this project, the work was not simply to implement a batch consumer or add a cache. It involved understanding an inherited processing flow, identifying where time was being spent, adapting multiple applications without discarding the existing incremental path, observing discrepancies between destinations, and introducing operational checks for a large historical reload.

AI assistance can help produce implementation options and accelerate coding. It does not, by itself, establish that the chosen approach is appropriate for the system, that its failure modes have been considered, or that the resulting data is correct.

I used AI assistance as a development aid, not as a substitute for responsibility for the changes. I do not claim that every technical decision was novel or that I independently designed the underlying platform. My contribution was applying existing engineering techniques to the constraints I encountered, validating behaviour through the evidence available to me, and recognising where the implementation still had limitations.

For a company working with financially important data, I believe this is the standard I should be held to: not merely delivering code, but being able to explain what it changes, what it protects, what it does not protect, and how I would detect when it has failed.
