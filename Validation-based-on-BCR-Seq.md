/u/home/t/taylorsh/scratch/imrep_SRA_validation_new

# Download RNA-Seq data


```
/u/home/h/harryyan//sratoolkit/bin/fastq-dump SRR5248348.sra.1

while read line; do sample1=$(echo $line | awk '{print $2}'); sample2=$(echo $line | awk '{print $1}'); echo "wget ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/${sample1}/${sample2}/${sample2}.sra">run_${sample2}.sh;done<samples2.txt

awk '{print $1"\t"substr($1,1,6)}' samples.txt >samples2.txt 
```

```
samples.txt :
samples.txt 
SRR5248346
SRR5248347
SRR5248348
SRR5248349
SRR5248350
SRR5248351
SRR5248352
SRR5248353
SRR5248354
SRR5248355
SRR5248356
SRR5248357
SRR5248358
SRR5248359
SRR5248360
SRR5248361
SRR5248362
SRR5248363
```