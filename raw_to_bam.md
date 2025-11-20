##Raw to Bams
#Steps used to process fastq files

1. Convert ora to fastq (only for new samples that were compressed using ora)
```
orad "$name"_R1.fastq.ora --ora-reference ./orad.2.7.0.linux/oradata --threads 8
```

2. Quality check
```
fastqc $name --threads 30
```

3. Trim
```
java -jar $EBROOTTRIMMOMATIC/trimmomatic-0.39.jar PE -threads 32 "$name"_R1.fastq.gz "$name"_R2.fastq.gz "$name"_R1_paired.fastq.gz "$name"_R1_unpaired.fq.gz "$name"_R2_paired.fastq.gz "$name"_R2_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10 SLIDINGWINDOW:4:15 MINLEN:36
```

4. Remove polyG tails
```
fastp --in1 $name_R1_paired.fastq.gz --in2 "$name"_R2_paired.fastq.gz --out1 "$name"_R1_paired_trimmed.fastq.gz --out2 "$name"_R2_paired_trimmed.fastq.gz  \
--cut_right --cut_right_window_size 4 --cut_right_mean_quality 20  \
--trim_poly_g -L -A --poly_g_min_len 10 --thread 32 -h "$name"_fastp.html
```

5. Map to reference
```
#map with bowtie2
bowtie2 -q --phred33 -p 30 --very-sensitive --rg-id "$name" --rg SM:"$name" --rg LB:"$name" -x $REFERENCE -1 $BASEDIR/"$name"_R1_paired_trimmed.fastq.gz -2 $BASEDIR/"$name"_R2_paired_trimmed.fastq.gz -S "$name".sam

#convert to bam
samtools view -bS -F 4 -@ 30 "$name".sam > "$name".bam

#filter mapped reads
samtools view -h -q 20 "$name".bam | samtools view -@ 30 -buS | samtools sort -@ 30 -o "$name"_sorted.bam
```

6. Remove duplicates
```
#markduplicates
java -jar $EBROOTPICARD/picard.jar MarkDuplicates I="$name"_sorted.bam O="$name"_dedup.bam M="$name"_dupstat.txt VALIDATION_STRINGENCY=SILENT REMOVE_DUPLICATES=true

#clip overlapping sequences
bam clipOverlap --in "$name"_dedup.bam --out "$name"_dedup_overlapclip.bam --stats
```
