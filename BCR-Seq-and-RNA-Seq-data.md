# Mixcr
```
while read line ; do echo "~/code/ImRep-Gtex/run_mixcr.sh /u/home/s/serghei/scratch/mixcr_bcrseq/data/${line}_1.fastq.gz /u/home/s/serghei/scratch/mixcr_bcrseq/data/${line}_2.fastq.gz ${line}">run_${line}.sh;done<samples.txt
```

```
qsub -m bse -cwd -V -N mixer1 -l h_data=16G,time=24:00:00 run_SRR5248346.sh
```

here
/u/home/s/serghei/scratch/mixcr_bcrseq

# Imrep

- running

```
qsub -cwd -V -N SRR5248346 -l h_data=16G,time=10:00:00 run.sh
/u/home/k/kwesel/scratch/new_fastq_PE/mergeBams
```
merge the rest of bams into simgle bam . After it is done run imrep

# BCR-Seq

```
cat *txt | sort | uniq | wc -l 
3669
/u/home/s/serghei/project/ProfilingAdaptiveImmuneRepertoires_GTEx/validation/BCR-Seq/IGH
```

merge into 1 file
```
cat *txt | grep -v "*" | sort | uniq >IGH_allSamples_BCR-SEQ.txt
```

# mixcr
get all IGH
```
cat * | sort | uniq >mixcr_IGH_allSamples.cdr3
/u/home/s/serghei/project/ProfilingAdaptiveImmuneRepertoires_GTEx/validation/BCR-Seq/mixcr/IGH
```

- IGH : mixcr and bcr-seq = 47 in common

# options for imrep to reduce number of IGH

```
qsub -cwd -V -N SRR5248346_o7 -l h_data=16G,time=10:00:00 run_SRR5248346_o7.sh 
/u/home/k/kwesel/scratch/new_fastq_PE/mergeBams
```
