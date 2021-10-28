Message:

/var/tmp/slurmd_spool/job1711768/slurm_script: Zeile 13: ./Allrun.singularity: Keine Berechtigung
Solution:

You have to set the execute permissions for the run scripts (e.g. Allrun.singularity) in ./DRL_py/env/base_case/agentRotatingWallVelocity/ using chmod +x command.