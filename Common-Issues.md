The following list is the product of my personal gatherings of errors, issues or things that I encountered, when setting up the repository.

## Error: Permission denied/Keine Berechtigung

**Procedure:**

Happened when trying to start a simulation with the python_job.py

**Message:**

```/var/tmp/slurmd_spool/job1711768/slurm_script: Zeile 13: ./Allrun.singularity: Keine Berechtigung```

**Solution:**

You have to set the execute permissions for the run scripts (e.g. Allrun.singularity) in ```./DRL_py/env/base_case/agentRotatingWallVelocity/``` using ```chmod +x``` command.


## Error: Compilter error parsing regexp: invalid escape sequence: '\u'

**Procedure:**

Happened when trying to start the singularity shell of the ```of_v2021.sif``` singularity container.


**Message:**

```
panic: regexp: Compile(`^PS1=[\u@\h \w] $`): error parsing regexp: invalid escape sequence: `\u`

goroutine 1 [running, locked to thread]:
regexp.MustCompile(0xc00011e9c0, 0x11, 0x1)
	regexp/regexp.go:311 +0x152
mvdan.cc/sh/v3/expand.(*Config).glob(0xc000026280, 0xc00008f1c0, 0x3a, 0xc000232eb0, 0xf, 0xf, 0x1, 0x0, 0x0, 0x0)
	mvdan.cc/sh/v3@v3.1.0/expand/expand.go:777 +0xb1e
mvdan.cc/sh/v3/expand.Fields(0xc000026280, 0xc000010c98, 0x1, 0x1, 0x0, 0x1000000, 0xd8bfa8, 0x3, 0xbf1d3c)
	mvdan.cc/sh/v3@v3.1.0/expand/expand.go:392 +0x399
mvdan.cc/sh/v3/interp.(*Runner).fields(0xc0001e8fc0, 0xc000010c98, 0x1, 0x1, 0x0, 0x1000001, 0x148bc2a)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:139 +0x5a
mvdan.cc/sh/v3/interp.(*Runner).cmd(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xe8bd80, 0xc0000be540)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:411 +0x3de
mvdan.cc/sh/v3/interp.(*Runner).stmtSync(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc000179370)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:275 +0x312
mvdan.cc/sh/v3/interp.(*Runner).stmt(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc000179370)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:256 +0x1e9
mvdan.cc/sh/v3/interp.(*Runner).stmts(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc0001fa080, 0x2, 0x4)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:586 +0x56
mvdan.cc/sh/v3/interp.(*Runner).cmd(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xe8bb00, 0xc0000bca40)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:300 +0xa8c
mvdan.cc/sh/v3/interp.(*Runner).stmtSync(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc0001792c0)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:275 +0x312
mvdan.cc/sh/v3/interp.(*Runner).stmt(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc0001792c0)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:256 +0x1e9
mvdan.cc/sh/v3/interp.(*Runner).call(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0x1002e000003de, 0xc0002064d0, 0x1, 0x1)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:717 +0x1b1
mvdan.cc/sh/v3/interp.(*Runner).cmd(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xe8bbc0, 0xc0001f4df0)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:335 +0x1696
mvdan.cc/sh/v3/interp.(*Runner).stmtSync(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc0001799a0)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:275 +0x312
mvdan.cc/sh/v3/interp.(*Runner).stmt(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc0001799a0)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:256 +0x1e9
mvdan.cc/sh/v3/interp.(*Runner).stmts(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xc0000d4500, 0xe, 0x10)
	mvdan.cc/sh/v3@v3.1.0/interp/runner.go:586 +0x56
mvdan.cc/sh/v3/interp.(*Runner).Run(0xc0001e8fc0, 0xe8de80, 0xc000120008, 0xe82440, 0xc0000bca00, 0xc0000bca00, 0x0)
	mvdan.cc/sh/v3@v3.1.0/interp/api.go:523 +0x2ec
github.com/sylabs/singularity/internal/pkg/util/shell/interpreter.(*Shell).Run(0xc0000bc9c0, 0xc000203200, 0xd8c798)
	github.com/sylabs/singularity@v0.0.0/internal/pkg/util/shell/interpreter/interpreter.go:223 +0x142
github.com/sylabs/singularity/internal/pkg/runtime/engine/singularity.runActionScript(0xc00012af60, 0x0, 0x0, 0xffffffffffffffff, 0x0, 0x0, 0xc0000d4380, 0xc000028000, 0x8)
	github.com/sylabs/singularity@v0.0.0/internal/pkg/runtime/engine/singularity/process_linux.go:793 +0x6f9
github.com/sylabs/singularity/internal/pkg/runtime/engine/singularity.(*EngineOperations).StartProcess(0xc0001a85c0, 0xe93700, 0xc000010c68, 0x0, 0x0)
	github.com/sylabs/singularity@v0.0.0/internal/pkg/runtime/engine/singularity/process_linux.go:163 +0x57d
github.com/sylabs/singularity/internal/app/starter.StageTwo(0x5, 0xc00000e200)
	github.com/sylabs/singularity@v0.0.0/internal/app/starter/stage_linux.go:58 +0x15d
main.startup.func1()
	command-line-arguments/main_linux.go:64 +0x3a
github.com/sylabs/singularity/internal/pkg/util/mainthread.Execute.func1()
	github.com/sylabs/singularity@v0.0.0/internal/pkg/util/mainthread/mainthread.go:21 +0x2f
main.main()
	command-line-arguments/main_linux.go:106 +0x5f
```

**Solution:**

Rebuilt the singularity container ```of_v2012.sif``` locally and transfer it again to the cluster and try again.

## Error: Exceeded job/step memory limit at some point.
**Procedure:**

Sometimes happens when a training of the environment model is executed. The process runs for about ~1 - 2 minutes and then shutsdown.

**Message:**
```
slurmstepd: error: Exceeded step memory limit at some point.
slurmstepd: error: Exceeded job memory limit at some point.
```

**Solution:**
Allocate more RAM to the processes by adding the following line to the sbatch script:
```
#SBATCH --mem=10000M
```
```10000M``` denotes the amount of RAM allocated in megabyte (MB).
