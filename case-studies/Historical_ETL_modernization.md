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
