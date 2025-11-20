##High coverage pipeline
# Steps from bams to VCFs

1. Index Bams
```
samtools index "$name"_dedup_overlapclip.bam
```

2. Individual VCF
```
gatk --java-options "-Xmx30G"  HaplotypeCaller --native-pair-hmm-threads 8 -R $REFERENCE -I "$name"_dedup_overlapclip.bam -O $name'_reindeer.g.vcf.gz' -ERC GVCF
```

3. Combine VCF by chromosomes
```
gatk --java-options "-Xmx90G" CombineGVCFs -R $REFERENCE \
-L $CHR_list \
--arguments_file $SAMPLE_list \
-O $SAMPLE_list'_'$CHR_list'_combined.g.vcf.gz'
```

4. Genotype VCFs
```
gatk --java-options "-Xmx10g" GenotypeGVCFs -R $REFERENCE \
-L $CHR_LIST -V $COMBINEVCF'_combined.g.vcf.gz' -O $COMBINEVCF'_genotyped.vcf.gz'
```

5. Filters
```
#remove indels and low depth SNPs
vcftools --gzvcf "$name".vcf.gz --remove-indels --minGQ 20 --min-meanDP 5 --minQ 20 --recode --recode-INFO-all --out "$name"_FilterStep1

#remove by missing data
vcftools --vcf "$name"_FilterStep1.recode.vcf --max-missing 0.95 --recode --recode-INFO-all --out "$name"_FilterStep2
```
