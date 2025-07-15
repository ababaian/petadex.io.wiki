## Overview

`PETadexSQL` database is an ordered and accessible way to access the `petadex` project data via [`pgadmin4`](https://www.pgadmin.org/) or your favourite PostgreSQL program.

## Connection Details

- Endpoint: `TBD`
- Database: `TBD`
- Username: `TBD`
- Password: `TBD`

# Tables

### `fastaa`

Amino acid sequences of accessions

The `Users` table stores user records.

| Name              | Type                     | Default | Nullable | Children        | Parents         | Comment |
| ----------------- | ------------------------ | ------- | -------- | --------------- | --------------- | ------- |
| id                | uuid                     |         | false    |                 |                 | primary.key |
| accession         | varchar(32)              |         | false    |                 |                 | GenBank / Logan Accession of the sequences |
| sequence          | text                     |         | false    |                 |                 | Full ORF amino acid sequence |
| created_at        | timestamp                |         | fase     |                 |                 | Auto     |

### 'aa_pos'

Amino acid identities at important positions and sites

| Name              | Type                     | Default | Nullable | Children        | Parents         | Comment |
| ----------------- | ------------------------ | ------- | -------- | --------------- | --------------- | ------- |
| id                | uuid                     |         | false    |                 |                 | primary.key |
| accession         | varchar(32)              |         | false    |                 |                 | GenBank / Logan Accession of the sequences |
| sequence          | text                     |         | false    |                 |                 | Full ORF amino acid sequence |
| created_at        | timestamp                |         | fase     |                 |                 | Auto     |