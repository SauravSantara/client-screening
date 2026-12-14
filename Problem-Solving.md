# Engineering Problem-Solving in the Age of Generative AI

I have approximately seven years of Java development experience and regularly use AI coding assistants to accelerate development and explore implementation approaches.

I don't believe writing code without AI is a meaningful differentiator anymore. What matters is how an engineer understands a problem, makes technical decisions, validates the outcome, and takes responsibility for the consequences.

The following example illustrates my approach through a large historical ETL project at UnitedHealth Group (UHG).

---

## Project: Historical ETL modernization

### Context and ownership

The requirement was to reload approximately two years of historical data, involving roughly two billion records, from Databricks into PostgreSQL and Adobe Experience Platform (AEP), applying updated business rules.

The existing architecture consisted of three applications:

1. **Producer:** Extracts data from Databricks and publishes it to Kafka.
2. **Data Handler:** Validates and transforms records before publishing them to another Kafka topic.
3. **AEP Ingestion:** Writes processed records to PostgreSQL and generates JSON files in Azure Blob Storage for AEP ingestion.

I inherited this architecture and the existing incremental-processing applications. My responsibility was to adapt them for the historical full-load requirement while preserving the incremental flow.

### 1. Problem: Record-by-record processing was too slow

**Investigation:** Databricks extraction was relatively fast. Batch-level logs showed that downstream record-by-record processing was the main bottleneck. Based on observed throughput, the Data Handler could take more than a week to complete the workload.

**My solution:**
- Introduced batch processing across all three applications, handling up to approximately 5,000 records per batch.
- Configured separate full-load Kafka topics, 50 partitions, and increased consumer concurrency.
- Introduced Kafka compression.
- Added batch-level logging to track processed counts and execution time.

**Outcome:** Each application could process its stage in approximately one day after the optimisations. This is an operational estimate, not a controlled benchmark; I do not have precise before-and-after throughput figures.

### 2. Problem: Repeated database lookups added unnecessary overhead

The Data Handler queried PostgreSQL's CLIENT table for individual members to determine their status.

**My solution:** Retrieved CLIENT data in bulk and used it as an in-memory lookup during processing, retaining an individual-query fallback when a member was not found.

**Trade-off:** The cache represented a snapshot rather than continuously refreshed production data. A subsequent timestamp-based catch-up process was needed to account for changes occurring during the historical load.

### 3. Problem: Different data domains required different identity rules

MEMBER and MEMBER_DEMOGRAPHICS needed to maintain the appropriate member record, while a member could have multiple distinct MEMBER_ELIGIBILITY records.

**My solution:**
- Modified the processing and persistence flow to support bulk database writes and duplicate handling.
- Propagated the existing sequence number through the Java flow so separate eligibility records could retain their identity.
- Added validation to exclude records with missing or invalid required fields.

The intended identity rules differed by data domain. I would not claim that SQL DISTINCT alone guaranteed selection of the latest record; that depends on the actual ordering and conflict-resolution logic.

### 4. Problem: Records needed to be verified between pipeline stages

With data moving through multiple applications and Kafka topics, increasing throughput alone was insufficient. Missing records had to be detectable.

**My solution:** Used controlled, sequential execution during the historical run:

1. Scaled the Data Handler consumer down while the Producer published records.
2. Checked Kafka lag and record counts across the 50 partitions against expected source volume.
3. Scaled up the Data Handler after checking the intermediate stage.
4. Applied the same controlled approach to the next stage.

The applications ran with one instance in the non-production environment because of resource constraints.

**Limitation:** Kafka lag and aggregate counts do not prove exactly-once delivery or complete data equivalence. Stronger validation would require reconciliation using business keys and record contents as well.

### 5. Problem: PostgreSQL and AEP outputs were not reconciling

During validation, I found discrepancies between PostgreSQL records and the expected AEP output. Some differences were intentional, such as records marked deleted remaining in PostgreSQL but being removed from AEP. Other discrepancies remained after accounting for this behaviour.

**My solution:** Changed the processing sequence so that the same batch of records was written to PostgreSQL and then immediately used to generate the corresponding JSON output. File rotation could split a batch across multiple files.

I also paused AEP ingestion during historical file generation and resumed it after the Java application had finished generating the files in Azure Blob Storage.

**Limitation:** These were sequential writes, not an atomic transaction across PostgreSQL and Blob Storage. A failure between the two operations could still leave inconsistent outputs. Pausing ingestion was an operational safeguard, not a complete atomic file-publication mechanism.

### 6. Problem: Large workloads needed restart support

**My solution:** Created a PostgreSQL checkpoint table to track MEMBER, DEMOGRAPHIC, and ELIGIBILITY processing states, including IN-PROGRESS, FAILED, and COMPLETED. The application used checkpoint information to resume after a restart.

The implementation reread records from the beginning until the previous checkpoint rather than using more efficient keyset pagination.

I also changed acknowledgement handling so failed processing would not automatically acknowledge the consumed input records.

**Limitation:** Replays could still produce duplicate processing. Database upserts were intended to make repeated writes harmless, but this did not establish exactly-once behaviour across PostgreSQL, JSON files, and AEP.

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
