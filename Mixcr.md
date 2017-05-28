
```
while read line ; do echo "~/code/ImRep-Gtex/run_mixcr.sh /u/home/s/serghei/scratch/mixcr_bcrseq/data/${line}_1.fastq.gz /u/home/s/serghei/scratch/mixcr_bcrseq/data/${line}_2.fastq.gz ${line}">run_${line}.sh;done<samples.txt
```
