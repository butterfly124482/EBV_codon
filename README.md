# EBV_codon
Reproducible Workflow and Parameter Settings
1. Data Preparation
Reference genome sequences used in this study include: NC_007605.1&NC_009334.1
2. Exon Extraction
Exon coordinates were parsed from CDS annotations. Both single-exon and multi-exon (“join”) structures were supported. Strand-specific extraction and reverse-complement transformation were applied where necessary.
Input: genome FASTA files and CDS annotation CSV
Output: exon-level FASTA files organized by gene and genome source
3. Sequence Similarity Search
BLASTN was used to identify homologous regions:
blastn -query sequence_filtered.fasta -subject exon.fasta -out output.tsv -outfmt "6 qseqid sseqid qstart qend sstart send evalue bitscore" -evalue 1e-10 -num_threads 1
4. Multiple Sequence Alignment
Multiple sequence alignment was performed using MAFFT:
mafft --auto input.fas > output_mafft.fas   
Alignment strategy automatically selected (--auto)
5. Phylogenetic Analysis
Phylogenetic trees were inferred using IQ-TREE:
iqtree -s input.fas -m MFP -bb 1000 -alrt 1000 -nt AUTO -safe -redo
6. Variant Calling and SNP Filtering
Variant processing was conducted using bcftools.
Indexing VCF files
for vcf in *.vcf.gz;do;tabix -p vcf ${vcf};done
Merging variants
bcftools merge --force-samples --missing-to-ref -Oz -o EBV_all_samples.raw.merge.vcf.gz
SNP extraction
bcftools view -v snps -m2 -M2 -Oz -o EBV_all_samples.snps.vcf.gz EBV_all_samples.raw.merge.vcf.gz
Convert to plain VCF
bcftools view EBV_all_samples.snps.vcf.gz -Ov > EBV_all_samples.snps.vcf
7. Genotype Matrix Construction
Genotype matrices were generated using PLINK:
Plink --vcf EBV_GC-Normal.snps.vcf --double-id --allow-extra-chr --make-bed --out EBV_GC_NPC
8. Genome-Wide Association Analysis
GWAS was performed using GEMMA.
Kinship matrix calculation
gemma -bfile  -gk 1 -o 
Association testing
gemma -bfile EBV_GC_NPC -k output/XX.txt -lmm 4 -p pheno.txt -o output
9. Codon Usage Bias Analysis
Codon usage bias was analyzed using multiple tools.
CodonW  http://genomes.urv.es/CAIcal/  
CAIcal   http://genomes.urv.es/CAIcal/
DAMBE  https://dambe.bio.uottawa.ca/DAMBE/dambe.aspx
10.R-based analysis 
Custom R scripts were used to calculate: 
ENC–GC3 plot
Neutrality plot (GC12 vs GC3)
Linear regression for neutrality analysis
PCA
