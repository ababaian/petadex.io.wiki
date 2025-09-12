## Overview

`PETadexSQL` database is an ordered and accessible way to access the `petadex` project data via [`pgadmin4`](https://www.pgadmin.org/) or your favourite PostgreSQL program.

## Connection Details

- Endpoint: `TBD`
- Database: `TBD`
- Username: `TBD`
- Password: `TBD`

# Petadex Database Schema

Auto-generated on Fri Sep 12 16:55:39 UTC 2025

## Tables

### DOCKING_DATA Table

**Description:** The outputted gibbs free energy of binding values from ligand docking

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id  | integer | No | nextval('docking_data_id_seq'::regclass) |  |
 | gene | character varying(32) | No |  | Unique gene identifier: refers to 'gene_metadata'. |
 | docking_job | character varying(7) | No |  | Unique job identifier: refers to 'docking_metadata'. |
 | minimum | real | No |  | The minimum gibbs free energy of binding |
 | first_quantile | real | No |  | The first quantile of gibbs free energy of binding |
 | median | real | No |  | The median of gibbs free energy of binding |
 | third_quantile | real | No |  | The third quantile of gibbs free energy of binding |
 | maximum | real | No |  | The maximum of gibbs free energy of binding |
 | mean | real | No |  | The mean of gibbs free energy of binding |
 | 95th_quantile | real | No |  | The 95th quantile of gibbs free energy of binding |
 | date_entered | timestamp with time zone | No | now() | Auto |


### DOCKING_METADATA Table

**Description:** The docking job parameters

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | software | ARRAY | No |  | A list of the software versions used in docking |
 | algorithm | ARRAY | No |  | The algorithm used to perform ligand docking |
 | substrate | ARRAY | No |  | The ligand docked |
 | gridbox_center | ARRAY | No |  | The [x,y,z] of the center of the gridbox |
 | gridbox_size | ARRAY | No |  | The size parameters of the gridbox: [x, y, z, spacing]. |
 | aligned_to | ARRAY | No |  | What pdb the receptor was aligned to. |
 | rigid_receptor | boolean | No |  | Was the receptor rigid or included flexible residues |
 | runs | integer | No |  | Number of runs performed |
 | ga_pop_size | integer | No |  | Parameter of the genetic algorithm |
 | ga_num_evals | integer | No |  | Parameter of the genetic algorithm |
 | ga_num_generations | integer | No |  | Parameter of the genetic algorithm |
 | smooth | real | No |  | Parameter of grid formation |
 | dielectric | real | No |  | Parameter of grid formation |
 | docking_job | character varying(7) | No |  | primary.key | Unique job identifier which has 2 letters (refers to the docking software) and 5 numbers (order of job).+
 ex. Ad00001 |
 | date_entered | timestamp with time zone | No | now() | Auto |


### FASTAA Table

**Description:** Primary table for storing biological amino acid sequence data. 

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | No |  | Unique accession of the sequence |
 | sequence | character varying | Yes |  | Full ORF amino acid sequence |
 | source | character varying | Yes |  | Database containing the accession or script used to synthesize the sequence |
 | date_entered | timestamp with time zone | Yes | now() | Auto |
 | parent_accessions | character varying | Yes |  |  |
 | genotype | character varying | Yes |  |  |
 | genotype_description | character varying | Yes |  |  |
 | synthetic | boolean | Yes |  |  |


### GENE_METADATA Table

**Description:** This table contains all of the metadata that is tied to a synthesized gene.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | gene | character varying | No |  | primary.key | Unique gene identifier. If the gene has a commonly used name, use that. Else, use an identifier with two letters (corresponding to the source) and 5 numbers corresponding to the order of synthesis from that source. Mutations are noted by _[mutation]. ex. = LG00001_[dTail] |
 | nickname | character varying | Yes |  | A common name for the gene that is randomly generated in the format of: adjective + noun. Automatically filled from nicknames_list. ex. DaffyDuck |
 | accession | character varying | Yes |  | The accession that refers to the database the nt sequence originated from |
 | orf_nt_sequence | character varying | Yes |  | The ORF nucleotide sequence |
 | left_homology_arm | character varying | Yes |  | The left homology arm used to insert the gene into the plasmid. |
 | right_homology_arm | character varying | Yes |  | The right homology arm used to insert the gene into the plasmid. |
 | batch | character varying | Yes |  | An identifier to the batch that the gene was ordered in. |
 | date_entered | timestamp with time zone | Yes | now() | Auto |
 | genetic_code | character varying | Yes |  |  |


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


### PDB-SECONDARY_STRUCTURES Table

**Description:** [Placeholder]

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | PDB_Name | character varying | No |  |  |


### PDB_ACCESSIONS Table

**Description:** [Placeholder]

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | URL | character varying | Yes |  |  |
 | accession | character varying(32) | Yes |  |  |
 | gene | character varying | No |  |  |
 | technique | character varying | Yes |  |  |
 | date constructed | character varying | Yes |  |  |


### PLATE_DATA Table

**Description:** This table contains all of the output readings from plate assays.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('plate_data_id_seq'::regclass) | primary.key |
 | gene | character varying | No |  | Unique gene identifier: refers to 'gene_metadata'. |
 | plate | character varying | No |  | Unique plate identifier: refers to 'plate_metadata'. |
 | plasmid | character varying | Yes |  | Plasmid expressing the gene |
 | column | integer | Yes |  | Column of the well |
 | row | integer | Yes |  | Row of the well |
 | normalization_method | character varying | No | 'raw'::character varying | The script name that normalized the data: default = "raw" |
 | readout_value | real | Yes |  | Measured value of the well |
 | colony_size | real | Yes |  | Size of the colony |
 | date_entered | timestamp with time zone | No | now() | Auto |


### PLATE_METADATA Table

**Description:** Relevant metadata for each plate run, corresponds to plate_data

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | plate | character varying | No |  | primary.key | Unique plate identifier with 2 letters (refers to the assay name) and 5 numbers (refers to order of plate creation) ex. HA00001 |
 | exp_name | character varying | Yes |  | Name of the experiment |
 | exp_description | character varying | Yes |  | A brief description of the experiment |
 | media | character varying | No |  | Unique media identifier that explains the readout value |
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
 | date_entered | timestamp with time zone | Yes |  | Automatically generated |


### PREV_FASTAA Table

**Description:** Legacy FASTAA table [to be removed]

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('pilot_id_seq'::regclass) | primary.key |
 | accession | character varying(32) | No |  | GenBank / Logan Accession of the sequences |
 | sequence | text | No |  | Full ORF amino acid sequence |
 | date_entered | timestamp with time zone | No | now() | Auto |
 | s3_url | text | Yes |  |  |
 | source | character varying | Yes |  | The source of the accession, where the possible sources are:+
 database (ex. SRR)                                                                                  +
 script for synthesizing (ex. AR_250501.sh)                                                          +
 accession => mutated from a given accession |


### SEQ_COLLECTIONS Table

**Description:** Contains the dataset that each sequence is associated with [pulled from]

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | collection | text | No |  | primary.key | Experiment / collection name |
 | accession_list | ARRAY | No |  | All accessions within the collection ['{name}', '{name}', {...}] |
 | created_at | timestamp with time zone | No | now() | Auto |


### TEMP_PDB_URLS Table

**Description:** Contains the s3 url that stores each protein’s structure according to its accession

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | pdb_id | text | Yes |  |  |
 | filename | text | Yes |  |  |
 | s3_url | text | Yes |  |  |


