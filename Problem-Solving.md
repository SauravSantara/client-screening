# Engineering Problem-Solving in the Age of Generative AI

I have approximately seven years of Java development experience and regularly use AI coding assistants to accelerate development and explore implementation approaches.

I don't believe writing code without AI is a meaningful differentiator anymore. What matters is how an engineer understands a problem, makes technical decisions, validates the outcome, and takes responsibility for the consequences.

The following example illustrates my approach through a large historical ETL project at UnitedHealth Group (UHG).

---

## Project: Historical ETL modernization (UHG CE)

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

## Project: Legacy reporting application modernization (UHG Optum Rx)

### Context and ownership

Our team was responsible for modernising approximately 50 legacy reports that previously used a mixture of older technologies and DB2/AS400. The reports supported user-triggered and event-triggered execution and generated outputs such as CSV, Excel, PDF and Word.

The modernised application used Java 21, Spring Boot, Maven, Azure SQL and Azure Blob Storage. The framework team handled incoming requests and communication with the UI. Our responsibility was to execute reports, maintain execution status and provide the generated files or failure information.

I initially worked with the development lead in a small team.

### 1. Problem: Rebuilding execution infrastructure using Spring Boot

**Investigation:** My initial implementation used Spring Boot to build the report execution flow. During development, I realised I was recreating capabilities such as execution tracking and step management that an established batch-processing framework already provided.

An internal AI utility suggested Spring Batch. I researched the framework and recognised that its execution model aligned with our requirements, particularly for reports that could run for extended periods.

**My decision:** I proposed using Spring Batch with Spring Boot instead of implementing the execution infrastructure ourselves.

**Outcome:** I completed the first working report implementation using Spring Batch after approximately three additional days of development, following an initial week spent exploring the Spring Boot-only approach.

### 2. Problem: Duplicated file-generation logic

Initially, individual reports contained their own implementations for generating output files.

**My solution:** Gradually extracted common file-generation functionality into reusable modules. Individual reports could invoke the appropriate generator rather than maintaining duplicated CSV, Excel and other output-generation code.

**Validation:** I manually compared generated files with expected legacy output, checking data, workbook and worksheet creation, formatting, borders, cell colours and charts where applicable.

### 3. Problem: Long-running reports and large output files

Some reports completed within minutes, while others could take considerably longer and produce much larger files.

**My solution:**
- Used Spring Batch chunk-oriented processing rather than loading entire database result sets into memory.
- Used a streaming database reader and configured chunk processing.
- Used processors for report-specific calculations and business rules where required.
- Used writers to append successive chunks to the same output file.
- Generated ZIP archives and uploaded completed outputs to Azure Blob Storage.
- Implemented retries for upload failures.

**Limitation:** The application did not provide complete recovery of partially generated files after an application failure. Spring Batch execution tracking did not, by itself, make the entire file-generation and upload process restartable.

### 4. Problem: Distinguishing report-generation failures from delivery failures

A report could be generated successfully but fail during upload to Azure Blob Storage.

**My solution:** Implemented upload retries and distinguished between report-generation failure and successful generation followed by unsuccessful upload. This allowed the framework to communicate a more accurate outcome to the UI.

**Limitation:** I cannot claim that ambiguous upload acknowledgements or duplicate-upload scenarios were explicitly handled.

### 5. Problem: Improving processing concurrency

Large reports provided an opportunity to investigate parallel processing within a single job execution.

**My investigation:** Explored Spring Batch partitioning and TaskExecutor-based execution to allow independent portions of a report to be processed concurrently.

The objective was to improve throughput without requiring multiple threads to share unsafe database readers or file writers.

**Limitation:** I would describe this as an optimisation explored during development, not claim a quantified performance improvement without supporting measurements.

### What this example demonstrates

1. **Framework selection:** I reconsidered the initial implementation when I recognised that an established framework could provide the execution capabilities we were rebuilding.
2. **Practical use of AI:** I evaluated an AI utility's recommendation rather than adopting generated implementation blindly.
3. **Maintainability:** I identified duplicated file-generation logic and moved common functionality into reusable modules.
4. **Operational awareness:** I considered long-running jobs, output storage, execution status and upload failures.
5. **Honest engineering judgement:** I recognise that execution metadata, file recovery and end-to-end restartability are separate concerns, and I do not claim capabilities that the implementation did not establish.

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
