# Lessons Learned

From our pilot experience, we summarized eight design principles for trustworthy research data systems, supporting evidence-preservation, auditability, reproducibility, and sustainability.

- **Raw data are immutable.** Raw exports remain the evidence layer and source of truth. Cleaning never modifies them in place.

- **Observed data outrank expected metadata.** Codebooks and schemas describe expectations; raw data exports show what actually exists. Disagreements generate audit findings rather than silent corrections.

- **Standardization is additive.** Canonical identifiers, dates, classifications, and matching results are appended as new fields while original values remain available for comparison.

- **Require agreement across evidence sources, and uncertainty remains visible.** Missing labels, classifications, or meanings remain blank or unknown until supported by an authoritative source or human review.

- **Make any processing of raw data reversible and explained.** Rely on deterministic rules wherever possible - reproducible rules are preferred over undocumented judgment.

- **Every delivered dataset should be self-contained.** A user should be able to interpret the cleaned data without locating undocumented side files including variable definitions, processing histories, and sources of truth.

- **Verification is iterative.** Failures and warnings return the workflow to the appropriate review stage before processing continues.

- **Knowledge discovery and data access remain independently controlled.** Users may discover that data exists without automatically receiving permission to view or modify. Access permissions are gated at the source files.
