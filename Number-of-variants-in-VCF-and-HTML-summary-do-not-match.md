
First of all, SnpEff probably giving you the right numbers, the mismatch might not be a bug, but a simple interpretation issue.

**Important:** 
It is important to remember that:
- The VCF format specification allows having multiple variants in a single line.
- A single variant can have more than one annotation, due to multiple transcripts (isoforms) of a gene.
- A single variant can have more than one annotation, due to or multiple (overlapping) genes in the genomic location of the variant.
- A single variant can span multiple genes (e.g. a translocation, large deletion, etc.)

When you counted the number of variants, did you actually took into account all these?
Many people who claim that there is a mismatch between the number of variants in the summary (HTML) file and the number of variants in the VCF file, are just making mistakes when counting the variants because they forget one or more of these previous items.

A typical scenario is that people are "counting the variants" using something like:
```
grep missense file.vcf | wc -l
```
This is counting lines in a VCF file, as opposed to counting variants or annotations and , as mentioned previously, the number of lines in a VCF file is not the same as the number of variants or the number of annotations.

