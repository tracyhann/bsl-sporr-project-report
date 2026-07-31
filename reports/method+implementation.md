# Method and Implementation

This section describes the design and implementation of a framework for **research data identity, harmonization, and provenance**. Although the framework was developed within a laboratory specializing in psychiatric and neuromodulation clinical research, its underlying principles are intended to be **adaptable to other research domains**. Design principles and lessons learned are summarized in Section 3.

## Stratified data identification schemas

Standardizing research data documentation, discovery, relations, and governance requires a **shared identification schema** that could consistently index data across clinical trials, modalities, and stages of the research workflow. Such a schema **makes relationships among otherwise fragmented datasets explicit** and provides a reliable foundation for downstream harmonization, curation, and provenance tracking.

Clinical trial data introduce several unique identification challenges. First, **protected health information (PHI) and de-identified research data are stored separately** and may be indexed through distinct systems. Second, **participant identifiers may change** over the course of a study. For example, an individual may receive one identifier during screening and another after enrollment. Third, **a single study may operate under multiple Institutional Review Board (IRB) protocols**, each with its own naming conventions, identifiers, data structures, and relative timeline definitions. Consequently, records associated with the same participant may appear under multiple identifiers and relative timepoints across systems.

To characterize these relationships, we consulted laboratory personnel with expertise in different stages of the clinical research workflow, reviewed study protocols and regulatory documentation, and examined the data structures of completed clinical trials. Based on this investigation, we developed a **stratified identification framework** that represents research entities at multiple levels of granularity, from studies and regulatory protocols to participants, visits, modalities, and individual data records (Figure 3).

![Stratified research data identification framework](method+implementation-assets/figure-1-stratified-identification.png)

**Figure 3. Stratified research data identification framework.** Colors distinguish universal identifiers from IRB-specific identifiers. A de-identified hierarchical composite index consisting of `{IRB protocol, screening ID, study participant ID, study arm, timepoint label, timestamp}` links participant-level identifiers with visit-, modality-, and record-level metadata across IRB protocols.

**Table 1. Core non-PHI terms used in the data identification framework.**

| Term | Definition | Example |
| --- | --- | --- |
| IRB protocol | Regulatory identifier associated with the protocol under which the data were collected or managed. | `IRB_CODE` |
| Screening ID | De-identified identifier assigned when an individual enters screening, before eligibility or enrollment is confirmed. | `SCREENING_ID` |
| Study subject ID | De-identified identifier assigned to an enrolled participant within a study or IRB protocol. | `s002` |
| Study arm | Treatment, control, or observational group to which a participant is assigned. | Arm 1, Arm 2 |
| Event | A study-defined activity or data-collection occasion, often represented as a REDCap event. An event may contain several instruments. | Screening, Baseline visit, Treatment week 1, Month 1 follow-up |
| Visit | A scheduled or completed participant encounter during which one or more procedures or assessments occur. | Visit 3 |
| Timepoint label | Standardized temporal label indicating when data were collected relative to enrollment, treatment, or another study milestone. | `V1`, Baseline, `V2`, `F1` |
| Instrument | A structured form, questionnaire, assessment, log, or data-entry module used to collect a defined set of variables. | `MADRS`, `treatment_session_log` |
| Modality | The type or source of data collected. | MRI, EEG, actigraphy, clinical assessment |
| Timestamp | Date and, when available, time associated with a specific acquisition, entry, or study activity. | `2026-06-01 14:32` |

## Semi-automated dataset cleaning workflow

Building on the stratified data identification framework, we developed a **semi-automated pipeline** for data discovery, harmonization, cleaning, organization, and provenance tracking (Figure 4). The workflow comprises four stages: **discovery, dictionary review, cleaning, and postprocessing**. Automated procedures identify participant identifiers, study events, arms, visits, instruments, variable labels, and potential inconsistencies across data exports and accompanying documentation.

**Manual review is incorporated at defined checkpoints.** During dictionary review, users reconcile automatically discovered terms within study protocols, data dictionaries, and codebooks, including IRB-specific conventions such as timepoint labels (`V1`, `V2`, and related variants). Users also review ambiguous identifiers, inconsistent instrument names, excluded records, sensitive variables, and other items flagged by the pipeline. A **final verification stage** performs structural checks and returns failures or warnings to the appropriate review step before downstream processing proceeds. This combination of **automation and expert supervision** helps ensure that study-specific terminology is interpreted accurately rather than normalized through unsupported assumptions.

The pipeline produces several complementary outputs. First, it creates a **self-documenting workbook** for each instrument, with separate sheets containing raw data, labeled raw data, cleaned data, excluded records, timepoint definitions, and variable-level dictionaries. Second, it generates **data maps** that describe each cleaned resource and record its relative location while preserving source-specific access controls. Third, it produces **processing reports** that document the operations performed, outputs generated at each stage, automated checks, manual decisions, warnings, and verification results ([data_processing_log_synthetic_example.pdf](https://drive.google.com/file/d/1Qc9fgfoW3kqpONF-eOyFpR72OHjQQ8gf/view?usp=drive_link)). Finally, the pipeline organizes derived datasets and documentation into a **standardized folder structure** suitable for transfer to an access-controlled shared environment such as Google Drive. File-level permissions and sheet-level editing protections can then be configured according to user roles and data sensitivity.

<figure class="processing-report-preview">
<iframe class="processing-report-pdf" src="../docs/data_processing_log_synthetic.pdf" title="Synthetic processing report PDF viewer" loading="lazy"></iframe>
<div class="processing-report-mobile-fallback">
<p>For a better view on phones, open the report in your device's PDF reader.</p>
<a class="processing-report-mobile-link" href="docs/data_processing_log_synthetic.pdf" target="_blank" rel="noopener">Open processing report PDF</a>
</div>
<figcaption><strong>Processing report example.</strong> Synthetic, de-identified output showing documented processing stages, automated checks, manual decisions, warnings, and verification results.</figcaption>
</figure>

We developed, calibrated, and refined the pipeline using **four completed clinical trials spanning six IRB protocols**. We also generated **synthetic clinical datasets** to evaluate robustness to edge cases that were uncommon or absent in the completed studies. These tests included changes in participant identifiers across study stages, inconsistent visit labels, overlapping screening identifiers, multiple IRB protocols, deprecated instruments, and duplicated or partially missing records. For example, synthetic records such as

<div class="synthetic-records" role="group" aria-label="Synthetic record examples">
<code class="synthetic-record">IRB_A_<mark>SCREENING_ID</mark>_PARTICIPANT_A_ARM_A_VISIT_A_<mark>YYYYMMDD</mark></code>
<code class="synthetic-record">IRB_B_<mark>SCREENING_ID</mark>_PARTICIPANT_B_ARM_B_VISIT_B_<mark>YYYYMMDD</mark></code>
</div>

> Given that the two masked protocol records are associated with the same study, the pipeline links `IRB_A_PARTICIPANT_A` with `IRB_B_PARTICIPANT_B` through an authorized identifier crosslink. The pipeline also links their masked visit records when the timepoints occur at the same timestamp. **Both derived associations are documented in the processing reports for manual review.**

were used to test whether the pipeline could associate records through an authorized identifier crosslink while preserving their IRB-specific participant identifiers, study arms, timepoints, and acquisition dates.

![Semi-automated data harmonization, cleaning, and provenance workflow](method+implementation-assets/figure-2-data-workflow.png)

**Figure 4. Semi-automated data harmonization, cleaning, and provenance workflow.** The pipeline includes four stages: **discovery**, **dictionary review**, **cleaning**, and **postprocessing**. Blue steps are automated, orange steps require manual review, green indicates final verification, and gray indicates an optional operation. Verification failures and warnings return records to the relevant manual review step before downstream processing continues.

## BSL Data Hub as an internal knowledge discovery layer

To support efficient navigation across studies and datasets, we organized research metadata, documentation, and resource links within an access-controlled Google Site, the **BSL Data Hub**. Its core design principle is the **separation of knowledge discovery from data access**. A user may be able to determine what data exists, understand their contents, and identify where they are stored **without automatically receiving permission** to view or modify the underlying files.

The Data Hub implements this separation through three permission layers. First, Google Sites controls who can view the published hub and who can edit its content. Second, datasets are indexed through linked Google Sheets that provide searchable metadata and resource links. Access to each spreadsheet is controlled at the file level, while protected sheets and ranges can restrict editing within the workbook. Third, each indexed resource links to its original storage location, where viewing and editing permissions are governed independently according to study membership, regulatory requirements, user role, and data sensitivity.

This layered structure **improves discoverability without overriding source access controls**. Restricted resources can therefore be represented in the Data Hub through approved metadata while the underlying data remains accessible only to authorized users. The BSL Data Hub is demonstrated in the slideshow below ([BSL-data-hub-demo.pdf](https://drive.google.com/file/d/1GswEGzf1mOXMWVQRIubq_83HaOnywEYM/view?usp=sharing)). A template Google Site of the same framework is published at: [Data Hub (template)](https://sites.google.com/stanford.edu/lab-data-hub-template/lab-data-hub?authuser=2).

<div class="resource-previews">
<article class="resource-preview">
<h4>BSL Data Hub Demo</h4>
<figure class="data-hub-demo-figure">
<div class="data-hub-slideshow" role="region" aria-label="BSL Data Hub demo slideshow" tabindex="0">
<div class="data-hub-slides">
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="1 of 7">
<img class="data-hub-slide-image" src="../media/data-hub-demo/01-homepage.png" alt="Screenshot of the BSL Data Hub homepage with navigation, search, and data resource links" loading="lazy">
</div>
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="2 of 7" hidden>
<img class="data-hub-slide-image" src="../media/data-hub-demo/02-completed-studies.png" alt="Screenshot of the completed studies overview with project summaries and links" loading="lazy">
</div>
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="3 of 7" hidden>
<img class="data-hub-slide-image" src="../media/data-hub-demo/03-study-overview.png" alt="Screenshot of a study-specific overview page showing aims, design, and key resources" loading="lazy">
</div>
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="4 of 7" hidden>
<img class="data-hub-slide-image" src="../media/data-hub-demo/04-data-collection.png" alt="Screenshot of a study-specific data collection page organized by data type" loading="lazy">
</div>
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="5 of 7" hidden>
<img class="data-hub-slide-image" src="../media/data-hub-demo/05-data-map.png" alt="Screenshot of a searchable study data map with locations, processing stages, and access levels" loading="lazy">
</div>
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="6 of 7" hidden>
<img class="data-hub-slide-image" src="../media/data-hub-demo/06-study-contacts.png" alt="Screenshot of a study contacts page listing leadership and subject-matter experts" loading="lazy">
</div>
<div class="data-hub-slide" role="group" aria-roledescription="slide" aria-label="7 of 7" hidden>
<img class="data-hub-slide-image" src="../media/data-hub-demo/07-publications.png" alt="Screenshot of an indexed publications page for study outputs" loading="lazy">
</div>
</div>
<figcaption class="data-hub-demo-caption">
<div class="data-hub-slide-caption" data-slide-caption><strong>Data Hub homepage</strong><span>Centralized access to study-specific pages, data resources, preprocessing tools, and QC materials, with native search across site content.</span></div>
<div class="data-hub-slide-caption" data-slide-caption hidden><strong>Completed studies overview</strong><span>Brief descriptions and links to completed projects support onboarding and help users become familiar with prior studies.</span></div>
<div class="data-hub-slide-caption" data-slide-caption hidden><strong>Study-specific overview</strong><span>A concise project page brings together the study aims, design, and key resources.</span></div>
<div class="data-hub-slide-caption" data-slide-caption hidden><strong>Study-specific data collection</strong><span>Available clinical, imaging, treatment, physiologic, subject-level, and regulatory data are organized in one location.</span></div>
<div class="data-hub-slide-caption" data-slide-caption hidden><strong>Study-specific data map</strong><span>Quick links to common datasets complement a searchable inventory of data locations, processing stages, and user access levels.</span></div>
<div class="data-hub-slide-caption" data-slide-caption hidden><strong>Study contacts</strong><span>Study leadership, data management, lab management, and modality-specific experts are easy to identify.</span></div>
<div class="data-hub-slide-caption" data-slide-caption hidden><strong>Publications</strong><span>Publications generated from study data are indexed alongside the study resources that supported them.</span></div>
<a class="preview-link data-hub-caption-link" href="https://drive.google.com/file/d/1GswEGzf1mOXMWVQRIubq_83HaOnywEYM/view?usp=sharing">Open the full PDF</a>
</figcaption>
<div class="data-hub-slide-controls">
<button class="data-hub-slide-button" type="button" data-direction="previous" aria-label="Previous slide">Previous</button>
<span class="data-hub-slide-status" aria-live="polite">Slide 1 of 7</span>
<button class="data-hub-slide-button" type="button" data-direction="next" aria-label="Next slide">Next</button>
</div>
</div>
</figure>
</article>
</div>
<div class="data-hub-demo-actions">
<a class="preview-button" href="https://sites.google.com/stanford.edu/lab-data-hub-template/lab-data-hub?authuser=2">Data Hub website template</a>
</div>
