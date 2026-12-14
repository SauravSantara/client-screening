# Engineering Problem Solving

## Project: UHG Consumer Engineering | Historical ETL Pipeline

**Duration:** Approximately 7–8 months  
**Technology:** Java 21, Spring Boot, Apache Kafka, Databricks, PostgreSQL, Azure Blob Storage, Adobe Experience Platform (AEP)

### Context

The project involved correcting historical member data in Adobe Experience Platform (AEP) by reprocessing approximately two years of data from Databricks, covering a dataset of around one billion records.

The existing ETL implementation was primarily designed for incremental, record-by-record processing. Reusing it for a large historical backfill raised concerns around processing time, database load, recovery from failures and data consistency.

I worked on extending the existing three-application Java ETL architecture to support this full historical load.

### Engineering problems and my contributions

**1. How could we process a very large historical dataset without relying on record-by-record processing?**

- I introduced batch processing across the existing Producer, Data Handler and AEP Ingestion applications.
- Kafka consumers were configured to process batches of up to 5,000 records, with 50 partitions and increased consumer concurrency.
- This reduced the reliance on individual-record processing and allowed multiple partitions to be processed concurrently.

**2. How could the historical load resume after an interruption without restarting the entire extraction?**

- I introduced a PostgreSQL checkpoint table to track processing status for the MEMBER, DEMOGRAPHIC and ELIGIBILITY data categories.
- The checkpoint information allowed the extraction application to identify its previous progress and resume processing after a restart.
- This avoided treating every interruption as a completely new historical extraction.

**3. How could we reduce repeated database lookups during transformation?**

- The Data Handler previously queried the PostgreSQL CLIENT table repeatedly for individual member records.
- I changed this to retrieve CLIENT reference data in bulk and maintain an in-memory cached version for lookups during batch processing.
- When a member was not found in the cached data, the application performed an individual database lookup as a fallback.
- This reduced repetitive database access during the large transformation workload.

**4. How could we improve database-write efficiency while preserving the required record identity rules?**

- The ingestion application originally checked whether individual records existed before deciding to insert or update them.
- I replaced this approach with bulk insert/upsert processing in PostgreSQL.
- I also handled the business identity rules for different data categories: duplicate member and demographic records needed to resolve to the appropriate latest record, whereas multiple eligibility records for the same member needed to remain distinct.
- For eligibility records, I preserved the existing sequence number through the Java processing flow to maintain their distinct identity.

**5. How could we support historical and incremental processing without maintaining separate application implementations?**

- I introduced a common `load.mode` configuration across all three applications.
- The configuration was supplied through Azure Pipelines Release environment variables.
- This allowed the applications to select the appropriate processing mode and Kafka topics while retaining the existing incremental-processing path.

**6. How could we prevent AEP from consuming incomplete JSON files during the historical load?**

- The ingestion application generated JSON files directly in the Azure Blob Storage location configured for AEP.
- Since AEP periodically checked that location for new files, it could attempt to consume a file while it was still being written.
- I therefore paused AEP ingestion before starting the historical load, allowed the Java application to finish generating all files, and resumed AEP ingestion afterwards.

**7. How could we identify processing problems across such a large dataset?**

- I added processing logs and counters to distinguish successful, skipped, invalid, deleted and failed records.
- I also captured batch-processing durations to help track execution and identify where processing was taking longer.

### Result

Extended the existing ETL architecture to support a large historical backfill through batch processing, parallel Kafka consumption, bulk database operations and checkpoint-based recovery.

The implementation retained the existing incremental-processing capability while introducing a separate full-load execution path. It also included operational controls for coordinating JSON file generation with AEP ingestion.

