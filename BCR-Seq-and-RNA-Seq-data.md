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
/u/home/k/kwesel/scratch/new_fastq_PE/tophat/SRR5248347/mapped
qsub -m bse -cwd -V -N imrep_SRR5248349 -l h_data=16G,time=10:00:00 run.sh
qsub -m bse -cwd -V -N imrep_SRR5248348 -l h_data=16G,time=10:00:00 run.sh
```

# ImReP vs mixcr vs BCR-Seq

```
comm -12 /u/home/s/serghei/scratch/mixcr_bcrseq/SRR5248347/mixcr_IGK.txt SRR5248347_IGK.cdr3 
CLQHNSYPQTF
CQQFDNLPLTF
CQQSYSSPPITF

```