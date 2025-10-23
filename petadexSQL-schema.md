## Overview

`PETadexSQL` database is an ordered and accessible way to access the `petadex` project data via [`pgadmin4`](https://www.pgadmin.org/) or your favourite PostgreSQL program.

## Connection Details

- Endpoint: `TBD`
- Database: `TBD`
- Username: `TBD`
- Password: `TBD`

---

# Petadex Database Schema

Auto-generated on Thu Oct 23 15:01:01 UTC 2025


## Tables

### AA_SEQ_FEATURES Table

**Description:** Contains per-residue physicochemical feature profiles for protein sequences. Each feature (mass, pi, hpath, pka, pkb, inter, octan) is stored as an array with one value per amino acid position, enabling protein characterization and machine learning analysis.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | text | No |  |  |
 | sequence | text | No |  |  |
 | sequence_length | integer | Yes |  |  |
 | created_at | timestamp without time zone | Yes | now() |  |
 | mass | ARRAY | Yes |  |  |
 | pi | ARRAY | Yes |  |  |
 | inter | ARRAY | Yes |  |  |
 | octan | ARRAY | Yes |  |  |
 | hpath | ARRAY | Yes |  |  |
 | pka | ARRAY | Yes |  |  |
 | pkb | ARRAY | Yes |  |  |


### DOCKING_DATA Table

**Description:** The table will contain the predicted conformation and gibbs free energy of binding for each run within a job.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | conformation | character varying | No |  |  |
 | docking_job | character varying(7) | No |  |  |
 | binding_energy | real | No |  |  |
 | date_entered | timestamp with time zone | No | now() |  |


### DOCKING_METADATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | docking_job | character varying(7) | No |  |  |
 | receptor | character varying | Yes |  |  |
 | ligand | character varying | Yes |  |  |
 | grixbox_center | ARRAY | Yes |  |  |
 | gridbox_size | ARRAY | Yes |  |  |
 | aligned_to | character varying | Yes |  |  |
 | rigid_receptor | boolean | Yes |  |  |
 | software | character varying | Yes |  |  |
 | algorithm | character varying | Yes |  |  |
 | evaluations | integer | Yes |  |  |
 | script | character varying | Yes |  |  |
 | date_entered | timestamp with time zone | No | now() |  |
 | date_ran | timestamp with time zone | Yes |  |  |


### FASTAA Table

**Description:** Primary table for storing biological amino acid sequence data of wildtype and mutant enzymes.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | No |  | Unique sequence identifier |
 | aa_sequence | character varying | Yes |  | Full ORF amino acid sequence |
 | source | character varying | Yes |  | Database containing the accession or method of synthesis |
 | date_entered | timestamp with time zone | Yes | now() | Auto |
 | genotype | character varying | Yes |  | HGVS nomenclature describing changes applied to the sequence |
 | genotype_description | character varying | Yes |  | Brief description of the genotype / modifications applied to the sequence |
 | synthetic | boolean | Yes |  | Is the sequence found within nature or synthetic |
 | parent_accessions | ARRAY | Yes |  | The accessions used to synthesize the sequence |
 | parent_genes | ARRAY | Yes |  | The genes used to synthesize the accession  |
 | synonyms | ARRAY | Yes |  | Common names of the enzyme |


### GENE_METADATA Table

**Description:** This table contains all of the metadata that is tied to a synthesized gene.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | gene | character varying | No |  | Unique gene identifier that is the common name of the gene or accession consisting of 2 letters (refers to the accession source) and 5 numbers (refers to order of synthesis) ex. LG00001 |
 | nickname | character varying | Yes |  | A common name for the gene that is randomly generated in the format of: adjective + noun. Automatically filled from nicknames_list. ex. DaffyDuck |
 | accession | character varying | Yes |  | The accession for the amino acid sequence of the gene |
 | orf_nt_sequence | character varying | Yes |  | The ORF nucleotide sequence |
 | left_homology_arm | character varying | Yes |  | The left homology arm used to insert the gene into the plasmid. |
 | right_homology_arm | character varying | Yes |  | The right homology arm used to insert the gene into the plasmid. |
 | batch | character varying | Yes |  | An identifier to the batch that the gene was ordered in. |
 | date_entered | timestamp with time zone | Yes | now() | Auto |
 | genetic_code | character varying | Yes |  | The organism that the gene was optimized for |


### INTERPRO_SCAN_RESULTS Table

**Description:** Stores relevant domains for the corresponding protein.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('interpro_scan_results_id_seq'::regclass) |  |
 | protein_id | character varying(255) | No |  |  |
 | sequence_md5 | character varying(32) | Yes |  |  |
 | sequence_length | integer | Yes |  |  |
 | library_name | character varying(100) | No |  |  |
 | signature_accession | character varying(100) | Yes |  |  |
 | signature_name | character varying(255) | Yes |  |  |
 | signature_description | text | Yes |  |  |
 | match_start | integer | Yes |  |  |
 | match_end | integer | Yes |  |  |
 | evalue | double precision | Yes |  |  |
 | score | double precision | Yes |  |  |
 | is_representative | boolean | Yes | false |  |
 | interpro_accession | character varying(50) | Yes |  |  |
 | interpro_name | character varying(255) | Yes |  |  |
 | interpro_description | text | Yes |  |  |
 | interpro_type | character varying(100) | Yes |  |  |
 | signature_type | character varying(100) | Yes |  |  |
 | model_accession | character varying(100) | Yes |  |  |
 | hmm_start | integer | Yes |  |  |
 | hmm_end | integer | Yes |  |  |
 | hmm_length | integer | Yes |  |  |
 | hmm_bounds | character varying(50) | Yes |  |  |
 | envelope_start | integer | Yes |  |  |
 | envelope_end | integer | Yes |  |  |
 | fragment_start | integer | Yes |  |  |
 | fragment_end | integer | Yes |  |  |
 | dc_status | character varying(50) | Yes | 'CONTINUOUS'::character varying |  |
 | binding_site_description | text | Yes |  |  |
 | binding_site_type | character varying(100) | Yes |  |  |
 | binding_site_num_locations | integer | Yes |  |  |
 | binding_position_start | integer | Yes |  |  |
 | binding_position_end | integer | Yes |  |  |
 | binding_residue | character(1) | Yes |  |  |
 | binding_confidence_score | double precision | Yes |  |  |
 | go_accessions | jsonb | Yes |  |  |
 | go_terms | jsonb | Yes |  |  |
 | pathway_database | character varying(100) | Yes |  |  |
 | pathway_accession | character varying(100) | Yes |  |  |
 | pathway_name | character varying(255) | Yes |  |  |
 | xref_name | character varying(100) | Yes |  |  |
 | xref_id_value | character varying(255) | Yes |  |  |
 | library_version | character varying(50) | Yes |  |  |
 | created_at | timestamp without time zone | Yes | CURRENT_TIMESTAMP |  |
 | updated_at | timestamp without time zone | Yes | CURRENT_TIMESTAMP |  |


### NICKNAMES_LIST Table

**Description:** Unique Adjustive-Noun Nickname for each protein.primary.key | Adjective + NounFrom: https://gist.github.com/hugsy/8910dc78d208e40de42deb29e62df913#file-english-adjectives-txt

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | nickname | character varying | No |  |  |


### PDB_ACCESSIONS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | pdb | character varying | No |  |  |
 | accession | character varying | Yes |  |  |
 | technique | character varying | Yes |  |  |
 | relaxed | boolean | Yes |  |  |
 | model | integer | Yes |  |  |
 | date_created | timestamp with time zone | Yes |  |  |
 | date_entered | timestamp with time zone | No | now() |  |


### PETADEX_LOGAN_MATCHES Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | parent | text | Yes |  |  |
 | child | text | Yes |  |  |
 | identity | numeric | Yes |  |  |
 | pval | numeric | Yes |  |  |


### PLATE_DATA Table

**Description:** This table contains all of the output readings from plate assays.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('plate_data_id_seq'::regclass) | primary.key |
 | gene | character varying | No |  | Refers to the gene that was measured |
 | plate | character varying | No |  | Refers to the plate identifier |
 | plasmid | character varying | Yes |  | Plasmid expressing the gene |
 | column | integer | Yes |  | Column of the well |
 | row | integer | Yes |  | Row of the well |
 | normalization_method | character varying | No | 'raw'::character varying | The script name that normalized the data: default = "raw" |
 | readout_value | real | Yes |  | Measured value of the well |
 | colony_size | real | Yes |  | Size of the colony |
 | date_entered | timestamp with time zone | No | now() | Auto |
 | measurement_type | character varying | Yes |  | The type of measurement the readout value corresponds to |


### PLATE_METADATA Table

**Description:** Relevant metadata for each plate assay, corresponds to plate_data

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | plate | character varying | No |  | Unique plate identifier with 2 letters (refers to the assay name) and 5 numbers (refers to order of plate creation) ex. HA00001 |
 | exp_name | character varying | Yes |  | Name of the experiment the plate was included in |
 | exp_description | character varying | Yes |  | A brief description of the experiment |
 | media | character varying | Yes |  | Unique media identifier |
 | timepoint_hours | real | Yes |  | Time read after pinning |
 | temp_celsius | real | Yes |  | Temperature of plate, if constant |
 | ph | real | Yes |  | pH of the media, if constant |
 | organism | character varying | Yes |  | Organism expressing the plasmid |
 | control_genes | ARRAY | Yes |  | List of genes acting as the controls |
 | operator | character varying | Yes |  | Who was in charge of the plate |
 | date_created | timestamp with time zone | Yes |  | Plate pinning date |
 | date_read | timestamp with time zone | Yes |  | Plate readout date |
 | date_entered | timestamp with time zone | No | now() | Auto |


### PREDICTED_SIGNAL_SEQUENCE Table

**Description:** Signal peptide cleavage site of sequences from fastaa table predicted using SignalP 6.0

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('predicted_signal_sequence_id_seq'::regclass) |  |
 | accession | text | Yes |  | Unique accession of the sequence |
 | organism | text | Yes |  | Organism type selected in SignalP 6.0 to guide prediction (Eukarya/Other) |
 | signal | text | Yes |  | Type of signal sequence predited by SignalP 6.0                                   +
 Possible signal for "Eukarya": SP(Sec/SPI), OTHER                                                            +
 Possible signal for "Other": SP(Sec/SPI), LIPO(Sec/SPII), TAT(Tat/SPI), TATLIPO(Tat/SPII), PILIN(Sec/SPIII) |
 | cleave_after | text | Yes |  | The site after which cleavage occurs |
 | p(signal) | double precision | Yes |  | Probability of the predicted signal type |
 | p(cleavage) | double precision | Yes |  | Probability of the predicted cleavage site |
 | script | text | Yes |  | Bash script used to automatically run the signal sequence prediction |
 | date_entered | timestamp with time zone | Yes | now() | Automatically generated |


### RECEPTOR_METADATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | receptor | character varying(7) | No |  |  |
 | accession | character varying | Yes |  |  |
 | preparation_method | character varying | Yes |  |  |
 | comments | character varying | Yes |  |  |
 | date_created | timestamp with time zone | Yes |  |  |
 | date_entered | timestamp with time zone | Yes | now() |  |


### SEQ_COLLECTIONS Table

**Description:** Contains the dataset that each sequence is associated with [pulled from]

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | collection | text | No |  | primary.key | Experiment / collection name |
 | accession_list | ARRAY | No |  | All accessions within the collection ['{name}', '{name}', {...}] |
 | created_at | timestamp with time zone | No | now() | Auto |


### SPATIAL_REF_SYS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | srid | integer | No |  |  |
 | auth_name | character varying(256) | Yes |  |  |
 | auth_srid | integer | Yes |  |  |
 | srtext | character varying(2048) | Yes |  |  |
 | proj4text | character varying(2048) | Yes |  |  |


### TEMP_PDB_URLS Table

**Description:** Contains the s3 url that stores each protein’s structure according to its accession

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | pdb_id | text | Yes |  |  |
 | filename | text | Yes |  |  |
 | s3_url | text | Yes |  |  |


## Materialized Views

### ACCESSION_ACTIVITY_VIEW Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | plasmid | character varying | Yes |  |  |
 | readout_value | real | Yes |  |  |
 | gene | character varying | Yes |  |  |
 | plate | character varying | Yes |  |  |
 | media | character varying | Yes |  |  |
 | timepoint_hours | real | Yes |  |  |
 | accession | character varying | Yes |  |  |
 | aa_sequence | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |


### LOGAN_MATCHES_WITH_SRA Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | child | text | Yes |  |  |
 | parent | text | Yes |  |  |
 | identity | numeric | Yes |  |  |
 | pval | numeric | Yes |  |  |
 | acc | text | Yes |  |  |
 | sample_acc | text | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | sra_study | text | Yes |  |  |
 | release_date | timestamp without time zone | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | collection_date_sam | date | Yes |  |  |
 | geo_loc_name_country_calc | text | Yes |  |  |
 | geo_loc_name_country_continent_calc | text | Yes |  |  |
 | geo_loc_name_sam | text | Yes |  |  |


### LOGAN_MATCHES_WITH_SRA_AND_TEMP Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | child | text | Yes |  |  |
 | identity | numeric | Yes |  |  |
 | pval | numeric | Yes |  |  |
 | acc | text | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | sra_study | text | Yes |  |  |
 | releasedate | timestamp without time zone | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | collection_date_sam | date | Yes |  |  |
 | geo_loc_name_country_calc | text | Yes |  |  |
 | geo_loc_name_country_continent_calc | text | Yes |  |  |
 | geo_loc_name_sam | text | Yes |  |  |
 | temperature | numeric | Yes |  |  |


### WITH_BIOSAMPLE_TEMP_DATA Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | biosample | text | Yes |  |  |
 | temperature | numeric | Yes |  |  |


### WITH_SRA_AND_BIOSAMPLE_LOC_METADATA Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | aa_sequence | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |
 | date_entered | timestamp with time zone | Yes |  |  |
 | genotype | character varying | Yes |  |  |
 | genotype_description | character varying | Yes |  |  |
 | synthetic | boolean | Yes |  |  |
 | parent_accessions | character varying[] | Yes |  |  |
 | parent_genes | character varying[] | Yes |  |  |
 | synonyms | character varying[] | Yes |  |  |
 | acc | text | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | sra_study | text | Yes |  |  |
 | releasedate | timestamp without time zone | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | biosamplemodel_sam | text | Yes |  |  |
 | collection_date_sam | date | Yes |  |  |
 | geo_loc_name_country_calc | text | Yes |  |  |
 | geo_loc_name_country_continent_calc | text | Yes |  |  |
 | geo_loc_name_sam | text | Yes |  |  |
 | biosam | text | Yes |  |  |
 | attribute_name | text | Yes |  |  |
 | attribute_value | text | Yes |  |  |
 | lat_lon | geometry | Yes |  |  |
 | elevation | numeric | Yes |  |  |
 | country | text | Yes |  |  |
 | biome | text | Yes |  |  |


### WITH_SRA_METADATA Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | aa_sequence | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |
 | date_entered | timestamp with time zone | Yes |  |  |
 | genotype | character varying | Yes |  |  |
 | genotype_description | character varying | Yes |  |  |
 | synthetic | boolean | Yes |  |  |
 | parent_accessions | character varying[] | Yes |  |  |
 | parent_genes | character varying[] | Yes |  |  |
 | synonyms | character varying[] | Yes |  |  |
 | acc | text | Yes |  |  |
 | sample_acc | text | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | sra_study | text | Yes |  |  |
 | release_date | timestamp without time zone | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | biosamplemodel_sam | text | Yes |  |  |
 | collection_date_sam | date | Yes |  |  |
 | geo_loc_name_country_calc | text | Yes |  |  |
 | geo_loc_name_country_continent_calc | text | Yes |  |  |
 | geo_loc_name_sam | text | Yes |  |  |
