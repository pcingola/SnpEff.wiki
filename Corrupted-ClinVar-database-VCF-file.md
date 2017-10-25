
Unfortunately, it seems that some version of ClinVar have illegal values.

For example, if you look into the file:

```
$ curl -s ftp://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh37/clinvar.vcf.gz | gunzip -c | grep "&base" | head -n 1

13	32890543	125955	G	A	.	.	ALLELEID=131493;CLNDISDB=MedGen:C2675520,OMIM:612555;CLNDN=Breast-ovarian_cancer,_familial_2;CLNHGVS=NC_000013.10:g.32890543G>A;CLNREVSTAT=no_assertion_criteria_provided;CLNSIG=Uncertain_significance;CLNVC=single_nucleotide_variant;CLNVCSO=SO:0001483;CLNVI=Breast_Cancer_Information_Core__(BRCA2):190-16&base_change=G_to_A;GENEINFO=BRCA2:675;MC=SO:0001627|intron_variant;ORIGIN=1;RS=276174799
```

As you can see, the "CLNVI" is:

```
CLNVI=Breast_Cancer_Information_Core__(BRCA2):190-16&base_change=G_to_A
```

This means that the CLNVI contains an illegal `'='` character.
The VCF specification clearly states that the equal sign is not allowed:

```
  Reference: https://samtools.github.io/hts-specs/VCFv4.3.pdf
  Section 1.2: "Character encoding, non-printable characters and characters with special meaning"

    Characters with special meaning (such as field delimiters ’;’ in INFO or ’:’ FORMAT fields) must be represented
    using the capitalized percent encoding:
      %3A : (colon)
      %3B ; (semicolon)
      %3D = (equal sign)
      ...
```

Furthermore, section 1.6.1.8 specifies:

```
  INFO - additional information: (String, no semi-colons or equals-signs permitted; commas are permitted only
  as delimiters for lists of values; characters with special meaning can be encoded using the percent encoding, see
  Section 1.2; space characters are allowed) 
```

So, you need to fix ClinVar by either: 
  i) Remove the "CLNVI" field from the VCF file
  ii) Fix the character coding for the offending values


# Fixing ClinVar's VCF database

Op