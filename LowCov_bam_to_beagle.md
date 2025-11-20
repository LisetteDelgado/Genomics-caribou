##Low coverage pipeline
# Steps from bams to Genotype likelihoods (GLs)

1. Index Bams
```
samtools index "$name"_dedup_overlapclip.bam
```

2. Global GLs
```
# Depth variables were chosen conservatively based on the number of samples and their depth
angsd -bam $BAMFILE -ref $REF -out $OUTPUT -P 30 \
-GL 1 -doGlf 2  -doMaf 1 -doMajorMinor 1 -doCounts 1 -doDepth 1 -dumpCounts 1 -doIBS 1 \
-makematrix 1 -doCov 1 -SNP_pval 1e-6 -setMinDepth $MINDP -setMaxDepth $MAXDP \
-minMapQ 20 -minQ 20 -minMaf 0.05 -minInd $MININD \
-uniqueOnly 1 -remove_bads 1 -only_proper_pairs 1 -C 50

# Create a SNP list
gunzip -c $OUTPUT'.mafs.gz' | cut -f 1,2,3,4 | tail -n +2 > $OUTPUT'_snps_list.txt'

# Index sites
angsd sites index $OUTPUT'_snps_list.txt'

# Create in regions format for downstream analyses
cut -f 1,2 $OUTPUT'_snps_list.txt' | sed 's/\t/:/g' > $OUTPUT'_snps_list.regions'

# Extract list of chromosomes
cut -f1 $OUTPUT'_snps_list.txt' | sort | uniq > $OUTPUT'_snps_list.chrs'
```
