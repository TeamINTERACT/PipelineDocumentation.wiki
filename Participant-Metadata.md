''Describe the different places where user metadata is collected (distinct from surveys), who inputs the data, into what kind of system, and how that data is updated/maintained.'' ($zoe)

Information about each participant was gathered from a number of different sources.

## INTERACT registration
In early studies, this information was collected manually by coordinators and saved in a local spreadsheet in each city. This information was then uploaded to [ComputeCanada](ComputeCanada) at the end of the study. Each coordinator used a slightly different nomenclature for their data, so they were converted to CSV and normalized before being ingested into the DB. [Wave 1 Metadata Ingest](Wave1MetadataIngest)

Beginning part way into Wave 2, a portal was created at Treksoft for coordinators to use for tracking participant information. This provides a consistent data format across all cities, and eliminates the data normalization step. CSV files are now downloaded directly from Treksoft at the end of each study and ingested into the DB. [Wave 2 Metadata Ingest](Wave2MetadataIngest)

## Treksoft registration
## Ethica registration

----
($sketched)