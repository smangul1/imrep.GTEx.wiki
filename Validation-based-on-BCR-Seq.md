
# Data

```
/u/home/s/serghei/scratch/imrep_review/validation
```

# Map reads 

```
while read line; do echo "/u/home/s/serghei/collab/code/rop-project/benchmark_RNASeq_aligners/code/run.hisat2.sh ${line}_1.fastq.gz ${line}_2.fastq.gz ${line}_GSNAP">run_${line}.sh;done<samples.txt
/u/home/t/taylorsh/scratch/data
ls run*sh | awk '{i+=1;print "qsub -cwd -V -N hisat"i" -l h_data=12G,highp,time=24:00:00 "$1}' >all.sh
```



# Download RNA-Seq data


```
while read line; do echo "/u/home/h/harryyan//sratoolkit/bin/fastq-dump ${line} --split-3" >run_${line}.sh;done<samples_sra.txt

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