RoStr's main executable is `rostr.sh`. It expects at least three additional arguments: input, output, pipeline. Additionally, it may take more pipelines, and even define variables, allowing users to override settings specified in the pipeline.


# Normally

Running RoStr in the most barebone way:
```
./rostr path/to/input path/to/output_dir ./pipelines/your/pipeline.sh
```

The output directory will be created upon running RoStr if necessary.


# Specification override

After the output directory is specified, any amount of variable declarations and pipeline definitions can be loaded. As the pipeline definitions are in bash again, you can can apply some logic to run certain parts of the pipeline, override specific options for special runs, run a pipeline from another party while only replacing the paths to executables, feed additional options for the pipeline, etc, etc.

In short, the functionality works as follows:
- For every argument, check if it is a file.   
-- If it is, source it.  
-- If it is not, declare it.  

> Note: The Bash command `source` causes whatever file it sources is run as if its contents were part of the rostr.sh scripts.  

> Note: Declare turns something like MYVAR=5 into an accessible variable `$MYVAR` which evaluates to `5`.

The declarations and pipeline definitions are applied in the order they appear in the execution call. A variable declared after a pipeline definition will not be accessible for the logic written in the pipeline itself (but will be available at runtime for any node using it).

For example, if we run a pipeline that needs a variable that may change every time, we can solve the problem as such:  
In the pipeline, do a little bash check to see if the variable is set correctly. This is straightforward bash logic, and any requirements you like should be scriptable.  
When running RoStr, we add the variable that should be declared before the pipeline:

```
./rostr path/to/input path/to/output_dir MY_VAR=~/my.file ./pipelines/your/pipeline.sh
```

To go all out with this idea, this would define a variable `MY_VAR` used in the pipeline, overwrite the settings in `pipeline.sh` with those in `mysettings.sh`, extend the pipeline with `extrapipe.sh`, and change the scheduler to local for this run instead of the default defined anywhere in the previous files:

```
./rostr \
    path/to/input path/to/output_dir \
    MY_VAR=~/my.file \
    ./pipelines/your/pipeline.sh \
    ./pipelines/your/mysettings.sh \
    ./pipelines/your/extrapipe.sh \
    SCHEDULER=local
```

Where the the extension in `extrapipe.sh` is possible by simple string concatenation:
```
PIPELINE="$PIPELINE nodeExtraA nodeExtraB"
```

# Folder and file structure

Upon starting, RoStr makes a basic folder structure for the output. Every sample supplied gets its own sub directory, and a special 'wide' directory is made for pipeline steps that combine all data.
```
...output/
...output/sampleA/
...output/sampleA/log/
...output/sampleB/
...output/sampleB/log/
...
...output/wide/
...output/wide/log/
```
The `/log/` directories contain the scheduler log files, both error and stdout. Should a job fail, this is the directory you should be looking in.

# Cancel

RoStr is not an 'active' pipeline framework. There is no script sitting around until the pipeline is completely finished, checking every output for correctness and only submitting jobs ('nodes') when previous ones were finished. By design, it is 'submit-and-forget'. Hence, it does not cancel a (partially) submitted pipeline upon an error. 

> Note: Unless ran using the `local` scheduler, then RoStr will just run every node in the pipeline by itself and therefore stick around, of course.

To figure out easily what jobs have been submitted and should be cancelled when you'd like to stop the pipeline, every job submitted has it's ID stored to the file `jobids-<timestamp>` in the output directory. A simple script should be able to read and cancel every jobid in this file, as I'm currently experimenting with for the 2-step submission for SGE.

Any error in a job disabling the rest of the pipeline usually leads to subsequent jobs failing, thus while needlessly populating the job queue of an HPC, it's unlikely to waste severe amounts of compute time. However, if possible I will look into automatic cancelation options should a job produce an error.

# Config

To ensure RoStr can be ran again with the exact same settings, all variables declared and pipelines loaded are concatenated in a `config-<timestamp>` file in the output directory. This file can be used as a pipeline definition and should enable you to rerun the exact same pipeline with all settings exactly the same (unless you moved some files and such of course).