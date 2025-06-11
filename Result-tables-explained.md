HI-FEVER creates many output tables providing comprehensive information about each candidate EVE. A detailed description of each table is below:

## Summary table

Recommended as the starting point for interpreting results, this table summarises information from all other tables and categorises each candidate EVE into likely-EVE, likely-retro, likely-transposon, likely-bamforvirae, likely-host and uncertain.

| Column | Description |
|----------|----------|
| Query locus  | Genomic coordinates of the candidate EVE  |
| n_hits_nr  | The number of hits the candidate EVE returned in the reciprocal DIAMOND search against the NCBI nr database |
| mean_bitscore_nr  | The mean bitscore of all hits to the nr database   |
| mean_hit_length_nr  | The mean length of all hits to the nr database   |
| best_bitscore_nr  | The best bitscore of all hits to the nr database   |
| common_title_nr  | The most common title of all nr hits |
| n_eukaryot_hits_nr  | The number of nr hits with eukaryotic taxonomy  |
| n_virus_hits_nr  | The number of nr hits with viral taxonomy  |
| best_title_nr  | The title of the best hit from the nr database   |
| best_hit_len_nr  | The length of the best hit from the nr database (aa)   |
| n_species_nr  | The number of different taxonomical species that the nr hits are from  |
| n_hits_rvdb  | The number of hits the candidate EVE returned in the reciprocal DIAMOND search against the RVDB database   |
| mean_bitscore_rvdb  | The mean bitscore of all hits to the RVDB database   |
| mean_hit_length_rvdb  | The mean length of all hits to the RVDB database   |
| best_bitscore_rvdb  | The best bitscore of all hits to the RVDB database   |
| n_eukaryot_hits_rvdb  | The number of RVDB hits with eukaryotic taxonomy   |
| n_virus_hits_rvdb  | The number of RVDB hits with viral taxonomy   |
| n_retros  | The number of RVDB hits with retroviral taxonomy (including caulimoviridae)  |
| rvdb_fams  | The taxonomic families associated with the RVDB hits   |
| rvdb_kings  | The taxonomic kingdoms associated with the RVDB hits   |
| best_title_rvdb  | The title of the best hit from the RVDB database   |
| best_hit_len_rvdb  | The length of the best hit from the RVDB database (aa)   |
| best_hit_fam  | The taxonomic family of the best hit from the RVDB database   |
| n_species_rvdb  | The number of different taxonomical species that the RVDB hits are from   |
| element_type  | Predicted category of the EVE locus  |
| introns  | The number of introns predicted in the genewise protein reconstruction   |
| frameshifts  | The number of frameshifts predicted in the genewise protein reconstruction   |
| stop_codons  | The number of stop codons predicted in the genewise protein reconstruction  |
| peptide_len  | The aa length of the reconstructed EVE protein   |
| assembly  | The host assembly where the EVE candidate was found   |
| hostName  |  The common name of the host where the EVE candidate was found  |

### Example
**Note**: Each row in this table correspond to a single EVE candidate. 
The `query_locus` column determines the genomic location of the element by specifying the contig and the start and end positions — e.g.,  `CM054434.2:106647871-106648203` correspond to an EVE in the contig `CM054434.2` from the nucleotides `106647871-106648203` in the Pan troglodytes assembly ` GCA_028858775.2`
```
query_locus     n_hits_nr       mean_bitscore_nr        mean_hit_length_nr      best_bitscore_nr        common_title_nr n_eukaryot_hits_nr         n_virus_hits_nr best_title_nr   best_hit_len_nr n_species_nr    n_hits_rvdb     mean_bitscore_rvdb      mean_hit_length_rvdb    best_bitscore_rvdb common_title_rvdb       n_eukaryot_hits_rvdb    n_virus_hits_rvdb       n_retros        rvdb_fams       rvdb_kings      best_title_rvdb    best_hit_len_rvdb       best_hit_fam    n_species_rvdb  element_type    introns frameshifts     stop_codons     peptide_len        assembly        hostName
CM054434.2:106647871-106648203  10.0    146.4   110.6   159.0   ankyrin repeat domain-containing protein 34A    10.0    0.0     ankyrin repeat domain-containing protein 34A       111.0   10.0    10.0    58.2    109.4   63.5    ankyrin repeat protein  0.0     10.0    0.0     Mimiviridae|nan    Bamfordvirae    ankyrin repeat protein  110.0   nan     7.0     likely-bamfordviridae   0       0       0       343     GCA_028858775.2    Pan troglodytes
CM054434.2:114315519-114315671  10.0    100.61  51.0    109.0   transcription termination factor 2 isoform      9.0     0.0     transcription termination factor 2 isoform 51.0    9.0     10.0    56.89   48.8    58.2    GTA     0.0     10.0    0.0     Baculoviridae|Phycodnaviridae      Bamfordvirae    hypothetical protein    50.0    Phycodnaviridae 10.0    likely-bamfordviridae   5       0       0       259     GCA_028858775.2    Pan troglodytes
```
# Information on the EVE candidates
## Reciprocal-rvdb-matches / Reciprocal-nr-matches
These tables list the full results from the DIAMOND reciprocal searches of each candidate EVE locus. One table reports hits from the RVDB database, whilst the other lists hits from the NCBI nr database. When using custom databases and searches, different numbers of files will be generated based on the number of reciprocal searches undertaken.

| Column | Description |
|----------|----------|
| Query locus   | Genomic coordinates of the candidate EVE  |
| Hit accession   | Accession of the database hit  |
| Percent identity   |  Percent aa identity between the candidate EVE and database hit  |
| Length   | Length of the match between the candidate EVE and database hit   |
| Mismatch   | Number of mismatches between the candidate EVE and database hit   |
| Gap open   | Penalties from gap open   |
| Query start  | Coordinates of the match start on the candidate EVE   |
| Query end  | Coordinates of the match end on the candidate EVE   |
| Hit start  | Coordinates of the match start on the database hit   |
| Hit end  | Coordinates of the match end on the database hit   |
| E-value  | E-value of the match: likelihood of the match between the candidate EVE and database hit occurring by chance   |
| Bitscore  | Bitscore of the match between the candidate EVE and database hit  |
| Hit taxid  | Taxid of the database match   |
| Hit scientific name  | Scientific name of the database match   |
| Hit superkingdom  | Superkingdom of the database match   |
| Hit kingdom  | Kingdom of the database match   |
| Hit phylum  | Phylum of the database match   |
| Hit title  | Title of the database match   |
| Full hit sequence  | aa sequence of the database match   |

## Genewise
This table contains detailed information of the genewise reconstruction of EVE proteins.

| Column | Description |
|----------|----------|
| Genomic locus   | Scaffold/chromosome/contig that contains the candidate EVE   |
| Genomic start | Start coordinates of the candidate EVE   |
| Genomic end | End coordinates of the candidate EVE  |
| Strand | Strand/direction of the candidate EVE   |
| EVE locus (full) | Genomic coordinates of the candidate EVE   |
| Source_fasta | The origin of the EVE sequence used for reconstruction: either context or strict   |
| Bitscore | The bitscore of the reconstruction  |
| Query | Reference protein used during EVE protein reconstruction   |
| Query start | Start of the aligned part of the reference protein  |
| Query end | End of the aligned part of the reference protein   |
| cDNA seq | Predicted cDNA sequence of the reconstructed EVE protein   |
| Peptide seq | Predicted peptide sequence of the reconstructed EVE protein   |
| Introns predicted | Number of introns predicted in the reconstructed EVE protein   |
| Frameshifts corrected | Number of frameshifts predicted in the reconstructed EVE protein   |
| Inframe stops removed | Number of stop codons predicted in the reconstructed EVE protein   |

## Predicted ORFs
This table contains the open reading frames (ORFs) in proximity to each candidate EVE. This is useful for determining if each candidate EVE is within an ORF naturally (without the need to reconstruct). It can also provide information on whether ORFs contain candidate EVEs and extend into the flanking regions.

| Column | Description |
|----------|----------|
| EVE locus   | Genomic loci of candidate EVE   |
| Coverage of locus by ORF  | Percentage of candidate EVE covered by predicted ORF   |
| Coverage of ORF by locus  | Percentage of predicted ORF covered by candidate EVE (ORFs can extend beyond the EVE coordinates)   |
| ORF start  | Coordinates of the ORF start   |
| ORF end  | Coordinates of the ORF end   |
| Strand  | Strand/direction of the ORF compared to the candidate EVE   |
| ORF translation  | aa traslation of the predicted ORF   |

## Hits taxonomy
This table contains the full taxonomy of nr and RVDB hits retrieved by HI-FEVER.

| Column | Description |
|----------|----------|
| Taxid   | NCBI Taxid of the hit   |
| Domain   | Domain eg. eukaryota or viruses   |
| Kingdom   | Kingdom eg. metazoa or orthornavirae  |
| Phylum   | Phylum eg. chordata or negarnaviricota  |
| Class   | Class eg. mammalia or monjiviricetes  |
| Order   | Order eg. rodentia or mononegavirales   |
| Family   | Family eg. muridae or bornaviridae   |
| Genus   | Genus eg. mus or carbovirus  |
| Species   | Species name eg. Mus musculus or Southwest carpet python virus |

# Information on the host genomes
## Assembly metadata
This table contains metadata about the host assemblies screened for EVEs, obtained from NCBI.

| Column | Description |
|----------|----------|
| SpeciesName   | Common name of the host   |
| AssemblyAccession  | NCBI accession of the assembly  |
| FtpPath_GenBank  | FTP download link to the assembly   |
| RefSeq_category | Indicates if the genome assembly is a reference genome  |
| AssemblyDescription  | Description of assembly  |
| Taxid  | Taxid of the host   |
| Organism  | Scientific name of the host with common name in parentheses   |
| SpeciesTaxid  | Taxid of the species. Often the same as the Taxid   |
| AssemblyStatus  | Level of assembly eg. chromosome, scaffold, contig   |
| ContigN50  | Minimum length of contigs that contain 50% of the assembly   |
| ScaffoldN50  | Minimum length of scaffolds that contain 50% of the assembly   |
| Coverage  | Sequencing coverage/depth  |

## Assembly stats
This table contains information about the host assemblies screened for EVEs. Reports common statistics useful for assessing the quality of the assembly based. For detailed interpretation of these metrics see: https://www.molecularecologist.com/2017/03/29/whats-n50/ 

| Column | Description |
|----------|----------|
| scaffold_n  | Number of scaffolds   |
| contig_n  | Number of contigs  |
| scaffold_bp  | Total bases contained in scaffolds   |
| contig_bp  | Total bases contained in contigs  |
| gap_percent | Percentage of gaps in the assembly   |
| scaffold_n50  | Minimum length of scaffolds that contain 50% of the assembly  |
| scaffold_l50  | Number of scaffolds that cover 50% of the total assembly  |
| contig_n50  | Minimum length of contigs that contain 50% of the assembly |
| contig_l50  | Number of contigs that cover 50% of the total assembly  |
| scaffold_n90  | Minimum length of scaffolds that contain 90% of the assembly  |
| scaffold_l90  | Number of scaffolds that cover 90% of the total assembly  |
| contig_n90  | Minimum length of contigs that contain 90% of the assembly  |
| contig_l90  | Number of contigs that cover 90% of the total assembly  |
| scaffold_max_length  | Length of the longest scaffold  |
| contig_max_length  | Length of the longest contig  |
| scaffold_n_greaterthan50k  | Number of scaffolds >50,000 bp  |
| scaffold_percent_greaterthan50k  | Percentage of scaffolds >50,000 bp  |
| gc_average  | Average gc content across the assembly  |
| gc_std  | Standard deviation of gc content across the assembly  |
| assembly_id  | NCBI accession and title of the assembly  |

## Host tax information
This table contains full taxonomical information about each host screened for EVEs. Essentially a mapping file.

| Column | Description |
|----------|----------|
| SpeciesName   | Common name of the host   |
| Lineage  | Full taxonomical lineage of the host   |
| TaxId  |  Taxid of the host  |

## Locus assembly map
This table correlates the EVE loci with the host genome assembly from which they came. Essentially a mapping file.

| Column | Description |
|----------|----------|
| EVE locus   | Genomic loci of candidate EVE   |
| Host assembly  | Host assembly where EVE was identified   |

# Intermediate files
## Forward matches
This file is generated from the initial DIAMOND search of viral protein queries against the host genome. Whilst every hit from this search is checked through the reciprocal DIAMOND steps, it can still be useful to return to this file and see the initial hits generated.

| Column | Description |
|----------|----------|
| Query accession   | ID of the query that matched the host genome  |
| Query start  | Coordinates of the match start on the query protein   |
| Query end  | Coordinates of the match end on the query protein  |
| EVE locus (full)  | Genomic coordinates of the query protein match on the host genome  |
| EVE locus (scaffold)   | Scaffold/chromosome/contig that the query protein matched to  |
| EVE locus start  | Start of the query protein match on the host scaffold/chromosome/contig  |
| EVE locus end  | End of the query protein match on the host scaffold/chromosome/contig  |
| EVE locus start  | Start of the query protein match on the host scaffold/chromosome/contig  |
| EVE locus end  | End of the query protein match on the host scaffold/chromosome/contig  |
| Frame   |  Open reading frame of the match on the host scaffold/chromosome/contig |
| Subject length  | Length of the host scaffold/chromosome/contig queried. This will be the same as the $diamond_chunk parameter set for the HI-FEVER run   |
| Query length  | Length of the protein query   |
| E-value  | E-value of the match: likelihood of the match between the candidate EVE and database hit occurring by chance   |
| Bitscore  | Bitscore of the match  |
| Percent identity   |  Percent aa identity between the candidate EVE and database hit  |
| Length   | Length of the match (aa)  |
| Mismatch   | The number of mismatches in the alignment between candidate EVE and database hit  |
| Gap open   | The number of gaps in the alignment between candidate EVE and database hit   |