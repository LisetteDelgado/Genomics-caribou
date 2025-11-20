## High coverage downstream analyses

1. PCA
```
plink -vcf $VCF'.recode.vcf' --threads 2 --double-id --keep-allele-order --allow-extra-chr --set-missing-var-ids @:# --make-bed --pca --out $VCF'_pca'
```

2. Admixture
```
# Test different K
admixture --cv highcov_71indv_autosomalchrs.binary.bed $k > log${k}.out
```

3. GWAS
```
# Obtain Bed files
plink --file $INPUT --allow-no-sex --allow-extra-chr --set-missing-var-ids @:# --make-bed --out $INPUT'.binary'

# Run GWAS
plink --bfile $BINARY --make-pheno $PHENO "migratory" --assoc --allow-no-sex --allow-extra-chr --out $OUT
```
