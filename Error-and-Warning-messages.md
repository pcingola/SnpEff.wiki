
SnpEff defines several messages in roughly 3 categories:

- INFO: An informative message
- WARNING: A problem in the reference genome definition that **MAY** result in an incorrect variant annotation
- ERROR: A problem in the reference genome definition that **WILL ALMOST CERTAINLY** result in an incorrect variant annotation

### INFO_REALIGN_3_PRIME
The variant has been realigned to the most 3-prime position within the transcript.

This is usually done to comply with HGVS specification to always report the most 3-prime annotation. While VCF requires to realign to the left-most of the reference genome, HGSV requires to realign to the most 3-prime. These two specifications are contradicting in some cases, so in order to comply with HGSV, sometimes a local realignment is required.

IMPORTANT: This message is just indicating that a realignment was performed, so ** when this INFO message is present, the original coordinates from the VCF file are not exactly the same as the coordinates used to calculate the variant annotation **

### WARNING_SEQUENCE_NOT_AVAILABLE

The exon does not have reference sequence information. 
The annotation may not be calculated (e.g. incomplete transcripts).

### WARNING_REF_DOES_NOT_MATCH_GENOME

The genome reference does not match the variant's reference.

For example, if the VCF file indicates that the reference at a certain location is 'A', while SnpEff's database indicates that the reference should be 'C', this WARNING would be added.

Under normal circumstances, there should be none of these warnings (or at most a handful). 

IMPORTANT: If too many of these warnings are seen, it is a severe problem.

A typical case when too many of these warning are seen is when trying to annotate using a different genome than the one used for alignment (e.g. reads are aligned to hg19 but variants are annotated to using hg38)


- WARNING_TRANSCRIPT_INCOMPLETE // Number of coding bases is NOT multiple of 3, so there is missing information for at least one codon.
- WARNING_TRANSCRIPT_MULTIPLE_STOP_CODONS // Multiple STOP codons found in a CDS (usually indicates frame errors un one or more exons)
- WARNING_TRANSCRIPT_NO_START_CODON // Start codon does not match any 'start' codon in the CodonTable
- WARNING_TRANSCRIPT_NO_STOP_CODON // Stop codon does not match any 'stop' codon in the CodonTable


### ERROR
- ERROR_CHROMOSOME_NOT_FOUND // Chromosome name not found. Typically due to mismatch in chromosome naming conventions between variants file and database, but can be a more severa problem (different reference genome)
- ERROR_OUT_OF_CHROMOSOME_RANGE // Variant is outside chromosome
- ERROR_OUT_OF_EXON //
- ERROR_MISSING_CDS_SEQUENCE // Missing coding sequence information
