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
