This section includes common issues and their solution while working on UNAV or CESGA HPC clusters while implementing the `nf-core/rnasplice` pipeline from Nextflow on 86 colorectal samples

# Issue 1 

Error executing process > 'NFCORE_RNASPLICE:RNASPLICE:DEXSEQ_DEU:DEXSEQ_COUNT (SRR17866822)

```
ERROR ~ Error executing process > 'NFCORE_RNASPLICE:RNASPLICE:DEXSEQ_DEU:DEXSEQ_COUNT (SRR17866822)'

Caused by:
  Process `NFCORE_RNASPLICE:RNASPLICE:DEXSEQ_DEU:DEXSEQ_COUNT (SRR17866822)` terminated for an unknown reason -- Likely it has been terminated by the external system


Command executed:

  dexseq_count.py DEXSeq.gff -p yes -f bam SRR17866822_sorted.bam -r pos SRR17866822.clean.count.txt -a 10 -s reverse
  
  cat <<-END_VERSIONS > versions.yml
  "NFCORE_RNASPLICE:RNASPLICE:DEXSEQ_DEU:DEXSEQ_COUNT":
      htseq: $(python -c "import pkg_resources; print(pkg_resources.get_distribution('htseq').version)")
  END_VERSIONS

Command exit status:
  -

Command output:
  (empty)

Command wrapper:
  slurmstepd: info: Setting TMPDIR to /scratch/5892498. Previous errors about TMPDIR can be discarded
  INFO:    Environment variable SINGULARITYENV_TMPDIR is set, but APPTAINERENV_TMPDIR is preferred
  INFO:    Environment variable SINGULARITYENV_NXF_TASK_WORKDIR is set, but APPTAINERENV_NXF_TASK_WORKDIR is preferred
  INFO:    Environment variable SINGULARITYENV_NXF_DEBUG is set, but APPTAINERENV_NXF_DEBUG is preferred
  [E::idx_find_and_load] Could not retrieve index file for 'SRR17866822_sorted.bam'
  100000 reads processed.
  200000 reads processed.
  300000 reads processed.
  400000 reads processed.
  500000 reads processed.
  600000 reads processed.
  700000 reads processed.
  800000 reads processed.
  900000 reads processed.
  1000000 reads processed.
  1100000 reads processed.
  1200000 reads processed.
  1300000 reads processed.
  1400000 reads processed.
  1500000 reads processed.
  1600000 reads processed.
  1700000 reads processed.
  1800000 reads processed.
  1900000 reads processed.
  2000000 reads processed.
  2100000 reads processed.
  2200000 reads processed.
  2300000 reads processed.
  2400000 reads processed.
  2500000 reads processed.
  2600000 reads processed.
  2700000 reads processed.
  2800000 reads processed.
  2900000 reads processed.
  3000000 reads processed.
  3100000 reads processed.
  3200000 reads processed.
  3300000 reads processed.
  3400000 reads processed.
  3500000 reads processed.
  3600000 reads processed.
  3700000 reads processed.
  3800000 reads processed.
  3900000 reads processed.
  4000000 reads processed.

Work dir:
  /mnt/lustre/scratch/nlsas/home/otras/cim/smv/work-rnasplice-86samples/a1/8c5906c8f2089d3ef56c32d8a46c71

Container:
  /mnt/lustre/scratch/nlsas/home/otras/cim/smv/singularity_images/depot.galaxyproject.org-singularity-htseq-2.0.2--py310ha14a713_0.img

Tip: when you have fixed the problem you can continue the execution adding the option `-resume` to the run command line

 -- Check '.nextflow.log' file for details
-[nf-core/rnasplice] Pipeline completed with errors-
WARN: Killing running tasks (26)
```

## Solution 1
- Move `/data`, `/genomes`, `/results`, `/work` folders into `$LUSTRE` 
- Modify `nextflow.config` to assign more cpus and memory:
```
      withName: 'NFCORE_RNASPLICE:RNASPLICE:DEXSEQ_DEU:DEXSEQ_COUNT' {
        cpus = 8
        memory = { 16.GB * task.attempt }
        time = '12h'
      }
```



<details>
  <summary>Solution 1</summary>
  Description
</details>

