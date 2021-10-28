If you encounter errors or misbehaviours it is recommended to first look into the different log and output files of python, SLURM or openFOAM:

**python**: ```DRL_py_beta\py.log```

**SLURM**: ```DRL_py_beta\slurm-0123456789.out```

**openFOAM**: ```DRL_py_beta\failed\log.*```


# Useful Links:

An issue I opened when setting up the repository on my unviserity's cluster:
https://github.com/FabianGabriel/Active_flow_control_past_cylinder_using_DRL/issues/7

# Common Issues:

The following list is the product of my personal gatherings of errors, issues or things that I encountered, when setting up the repository.

### Error: Permission denied/Keine Berechtigung
**Message:**

```/var/tmp/slurmd_spool/job1711768/slurm_script: Zeile 13: ./Allrun.singularity: Keine Berechtigung```

**Solution:**

You have to set the execute permissions for the run scripts (e.g. Allrun.singularity) in ```./DRL_py/env/base_case/agentRotatingWallVelocity/``` using ```chmod +x``` command.
