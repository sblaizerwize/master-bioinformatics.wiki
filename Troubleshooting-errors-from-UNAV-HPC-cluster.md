This section includes common issues and their solution while working on UNAV HPC cluster while implementing the `nf-core/rnasplice` pipeline from Nextflow on 86 colorectal samples

# Issue 1 

```
Apr-13 21:10:28.269 [Task monitor] DEBUG n.processor.TaskPollingMonitor - Task completed > TaskHandler[jobId: 265141; id: 135; name: NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST (tumor_eocrc-normal_eocrc); status: COMPLETED; exit: 140; error: -; workDir: /home/samarquez/tfm-rnaseq/work-nextflow/b4/81f42cf7af38c71fd2d2e3d499289c started: 1776064285253; exited: 2026-04-13T19:10:25Z; ]
Apr-13 21:10:28.353 [TaskFinalizer-4] DEBUG nextflow.processor.TaskProcessor - Handling unexpected condition for
  task: name=NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST (tumor_eocrc-normal_eocrc); work-dir=/home/samarquez/tfm-rnaseq/work-nextflow/b4/81f42cf7af38c71fd2d2e3d499289c
  error [nextflow.exception.ProcessFailedException]: Process `NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST (tumor_eocrc-normal_eocrc)` terminated with an error exit status (140)
Apr-13 21:10:28.464 [TaskFinalizer-4] ERROR nextflow.processor.TaskProcessor - Error executing process > 'NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST (tumor_eocrc-normal_eocrc)'

Caused by:
  Process `NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST (tumor_eocrc-normal_eocrc)` terminated with an error exit status (140)


Command executed:

  mkdir -p tumor_eocrc-normal_eocrc/rmats_post
  
  rmats.py \
      --gtf gencode.v49.primary_assembly.annotation.gtf \
      --b1 tumor_eocrc_bamlist.txt \
      --b2 normal_eocrc_bamlist.txt \
      --od tumor_eocrc-normal_eocrc/rmats_post \
      --tmp tumor_eocrc-normal_eocrc/rmats_temp \
      -t paired \
      --libType fr-firststrand \
      --readLength 40 \
      --variable-read-length \
      --nthread 4 \
      --tstat 4 \
      --cstat 0.0001 \
      --task post \
      --paired-stats \
       \
       \
       \
      --allow-clipping \
      1> tumor_eocrc-normal_eocrc/rmats_post.log
  
  cat <<-END_VERSIONS > versions.yml
  "NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST":
      rmats: $(echo $(rmats.py --version) | sed -e "s/v//g")
  END_VERSIONS

Command exit status:
  140

Command output:
  (empty)

Command error:
  INFO:    Environment variable SINGULARITYENV_TMPDIR is set, but APPTAINERENV_TMPDIR is preferred
  INFO:    Environment variable SINGULARITYENV_NXF_TASK_WORKDIR is set, but APPTAINERENV_NXF_TASK_WORKDIR is preferred
  INFO:    Environment variable SINGULARITYENV_NXF_DEBUG is set, but APPTAINERENV_NXF_DEBUG is preferred

Work dir:
  /home/samarquez/tfm-rnaseq/work-nextflow/b4/81f42cf7af38c71fd2d2e3d499289c

Container:
  /home/samarquez/tfm-rnaseq/singularity-images/depot.galaxyproject.org-singularity-mulled-v2-8ea76ff0a6a4c7e5c818fd4281abf918f92eeeae-121e48ab4817ec619c157a346458efca1ccf3c0a-0.img

Tip: view the complete command output by changing to the process work dir and entering the command `cat .command.out`
Apr-13 21:10:28.468 [TaskFinalizer-4] DEBUG nextflow.Session - Session aborted -- Cause: Process `NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST (tumor_eocrc-normal_eocrc)` terminated with an error exit status (140)
```

## Proposed solution 1
Increase memory in .config file 

```
withName: 'NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST' {
    scratch = true
    cpus = 4
    memory = { 16.GB * task.attempt }
    time = '12h'
}
```

<details>
  <summary>Before</summary>
  <code>
  withName: 'NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST' {
    scratch = true
    cpus = 4
    memory = { 8.GB * task.attempt }
    time = '12h'
  }
  </code>
</details>

<details>
  <summary>After</summary>
  <code>
  withName: 'NFCORE_RNASPLICE:RNASPLICE:RMATS:RMATS_POST' {
    scratch = true
    cpus = 4
    memory = { 16.GB * task.attempt }
    time = '12h'
  }
  </code>
</details>

