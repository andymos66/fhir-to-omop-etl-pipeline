# fhir-to-omop-etl-pipeline

# HL7 FHIR to OMOP CDM v5.5 ETL Pipeline

An end-to-end, idempotent clinical data engineering pipeline transforming synthetic **HL7 FHIR R4/R5 Patient Bundles** into **OMOP CDM v5.5** on PostgreSQL, aligned with the **HL7 FHIR to OMOP Implementation Guide (`hl7.fhir.uv.omop`)**.

---

## Architecture & Engineering Highlights

```text
[Synthea FHIR Bundles (.json)]
        │
        ▼  (Python: psycopg2 batch upsert)
[PostgreSQL: staging schema (Bronze)]
        │
        ▼  (SQL: Athena Vocabulary + Domain Router)
[PostgreSQL: omop_cdm v5.5 (Silver/Gold)]
        │
        ▼  (SQL Audits / OHDSI DQD)
[Data Quality & Mapping Coverage Metrics]

• Tech Stack: Python (psycopg2), PostgreSQL, OMOP CDM v5.5, OHDSI Athena Vocabularies (SNOMED, LOINC, RxNorm, CVX), HL7 FHIR R4/R5.
• Domain-Driven Routing: Assigns OMOP target tables via CONCEPT.domain_id and CONCEPT_RELATIONSHIP (Maps to) rather than assuming a 1:1 split by FHIR resource type.
• Concept Governance: Enforces standard_concept = 'S' in *_concept_id (defaulting to 0 when unmapped), preserves non-standard codes in *_source_concept_id, and retains verbatim raw values in *_source_value.
• Idempotency & Deterministic Keys: Uses ON CONFLICT upserts in staging and deterministic 64-bit integer surrogate keys (abs(hashtextextended(fhir_id, 0))) so re-runs and incremental batches never duplicate records.


Setup & Database Initialization Runbook


1. Create Database & Schemas (pgAdmin 4)

1. Create database omop.
2. Create schemas omop_cdm (standardized warehouse) and staging (raw flattened FHIR landing zone).

2. Prepare & Run Phase 1 DDL Scripts

1. Download the 4 PostgreSQL scripts from OHDSI/CommonDataModel (inst/ddl/5.5/postgresql).
2. Replace @cdmDatabaseSchema with omop_cdm across all 4 files (Ctrl + Shift + H in VS Code).
3. Execute tables and primary keys first (hold off on indexes and foreign keys until vocabularies are loaded):
	• OMOPCDM_postgresql_5.5_ddl.sql
	• OMOPCDM_postgresql_5.5_primary_keys.sql

3. Load OHDSI Athena Vocabularies

 1. Download an OMOP CDM v5 bundle from OHDSI Athena including defaults + SNOMED, LOINC, RxNorm, and CVX.
 2. Extract to C:\athena_vocab\ (Note: PostgreSQL's NETWORK SERVICE on Windows throws Permission denied if reading from OneDrive folders; alternatively use client-side \copy in PSQL Tool).
 3. Bulk load using QUOTE E'\b' to prevent unescaped double-quotes in medical terms from breaking CSV parsing:


COPY omop_cdm.domain FROM 'C:/athena_vocab/DOMAIN.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.vocabulary FROM 'C:/athena_vocab/VOCABULARY.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.concept_class FROM 'C:/athena_vocab/CONCEPT_CLASS.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.relationship FROM 'C:/athena_vocab/RELATIONSHIP.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.concept FROM 'C:/athena_vocab/CONCEPT.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.concept_relationship FROM 'C:/athena_vocab/CONCEPT_RELATIONSHIP.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.concept_synonym FROM 'C:/athena_vocab/CONCEPT_SYNONYM.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.concept_ancestor FROM 'C:/athena_vocab/CONCEPT_ANCESTOR.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');
COPY omop_cdm.drug_strength FROM 'C:/athena_vocab/DRUG_STRENGTH.csv' WITH (FORMAT csv, DELIMITER E'\t', HEADER true, QUOTE E'\b');

4. Build Indexes, Clean Vocabulary Orphans & Enforce Constraints
 1. Boost session memory before building indexes on multi-million-row vocabulary tables:
 SET maintenance_work_mem = '1GB';
 Run OMOPCDM_postgresql_5.5_indices.sql.
 2. Remove relationship/synonym/ancestor references pointing to unpurchased restricted vocabularies (e.g., concept_id = 700360) before enforcing foreign keys:
   DELETE FROM omop_cdm.concept_relationship cr
  WHERE NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = cr.concept_id_1)
   OR NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = cr.concept_id_2);

  DELETE FROM omop_cdm.concept_synonym cs
  WHERE NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = cs.concept_id);

  DELETE FROM omop_cdm.concept_ancestor ca
  WHERE NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = ca.ancestor_concept_id)
   OR NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = ca.descendant_concept_id);

  DELETE FROM omop_cdm.drug_strength ds
  WHERE NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = ds.drug_concept_id)
   OR NOT EXISTS (SELECT 1 FROM omop_cdm.concept c WHERE c.concept_id = ds.ingredient_concept_id);
 3. Run OMOPCDM_postgresql_5.5_constraints.sql and populate omop_cdm.cdm_source.

 
3-Week Implementation Roadmap

• Week 1 — Core Ingestion & Encounter Linking
	• [x] Initialize OMOP CDM v5.5 schema, Athena vocabularies, and cdm_source metadata
	• [ ] Idempotent Python ingestion (Patient, Condition) into staging
	• [ ] Map Patient -> person and Condition -> condition_occurrence
	• [ ] Add Encounter -> visit_occurrence and link visit_occurrence_id on clinical events
• Week 2 — Domain Routing & Vocabulary Triage
	• [ ] Route FHIR Observation into measurement vs. observation by target domain_id (with UCUM unit mapping)
	• [ ] Map MedicationRequest / Immunization -> drug_exposure
	• [ ] Triage unmapped codes (*_concept_id = 0) using OHDSI Usagi and load source_to_concept_map
• Week 3 — CRO Data Quality & Lineage
	• [ ] Add etl_run_log tracking batch timestamps, file counts, and row metrics
	• [ ] Run SQL quality gates and OHDSI DataQualityDashboard (DQD) checks
	• [ ] Publish cohort mapping coverage metrics in this README


