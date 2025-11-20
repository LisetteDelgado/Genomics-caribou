## Low coverage downstream analyses

1. PCA
```
pcangsd -b $FILE'.beagle.gz' -t 30 --iter 500 --selection --sites_save -o $FILE'_pcangsd'
```

2. Allele frequency (SAF)
```
angsd -b $POP.files -ref $REF -anc $REF -out $POP -P 30 \
-GL 1 -doSaf 1 -doMajorMinor 3 -doMaf 1 -doCounts 1 -doDepth 1 -dumpCounts 1 \
-setMinDepth $MINDP -setMaxDepth $MAXDP -minInd $MININD -minQ 20 -minMapQ 20 \
-uniqueOnly 1 -remove_bads 1 -only_proper_pairs 1 -trim 0 -C 50 \
-sites $SNPLIST -rf $CHRLIST
```

3. FST using RealSFS
```
# Do 2dSFS for pairwise
$REALSFS $BASEDIR'/'$POP1'.saf.idx' $BASEDIR'/'$POP2'.saf.idx' -P 30 -fold 1 > $POP1'.'$POP2'.folded.sfs'

# Start Fst estimation
$REALSFS fst index $BASEDIR'/'$POP1'.saf.idx' $BASEDIR'/'$POP2'.saf.idx' -sfs $POP1'.'$POP2'.folded.sfs' -fold 1 -fstout $POP1'_'$POP2'_folded.pbs' -whichFst 1

# Convert Fst to binary
$REALSFS fst print $POP1'_'$POP2'_folded.pbs.fst.idx' > $POP1'_'$POP2'_Fst_list.txt'
```

4. Admixture
```
# Test different Ks, run in triplicates
$NGSADMIX -likes $beagle'.beagle.gz' -K $K -o $beagle'_ngsAdmix_K'$K'_out.1' -P 16
```
