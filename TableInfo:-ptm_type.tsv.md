This table *must not* be manually created. Users should skip this, and all other tables marked "Built by script" in [this summary](./C2M2-Table-Summary), preparing only the rest of their datapackage's TSV files (those marked "Prepared by submitter") for submission. Once the "Prepared by submitter" tables are ready, users should then use the [C2M2 submission prep script](https://osf.io/bq6k9/) to automatically proteinrate this table (and the other "Built by script" tables) using the information in the "Prepared by submitter" tables.

The protein.tsv table will have as many rows as the number of unique UniProt terms appearing in the `protein` column of [biosample_protein.tsv](./TableInfo:-biosample_protein.tsv) and [collection_protein](./TableInfo:-collection_protein.tsv)


Field | Field Description | Required? | Field Value Type | Extra Info 
------|-------------------|:-----------:|:-------------:|------------
**id** | A valid ptm_type ID from Gene Ontology | Required | string | Example: `GO:0006486` OR `GO:0006468`
**name** | A short, human-readable, machine-readable label for this Gene Ontology term | Required | string | protein glycosylation OR protein phosphorylation
**description** | A human-readable description of this Gene Ontology term | Optional | string | A suitable GO term from the biological process branch (e.g., Browse at [obolibrary](https://www.ebi.ac.uk/ols4/ontologies/go/classes/http%253A%252F%252Fpurl.obolibrary.org%252Fobo%252FGO_0008150?lang=en) OR [AmiGO](https://amigo.geneontology.org/amigo/dd_browse)), excluding regulation
**synonyms** | A list of synonyms for this term as identified by the Gene Ontology metadata | Optional | JSON array of strings | Example: [“text1”, “text2”]. Provide an empty JSON array [] if a value is null.
