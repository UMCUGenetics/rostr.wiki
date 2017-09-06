Providing simply a set of nodes is not going to cut it just yet. Variables that are used in the pipeline need to be defined, nodes may or may not be used and the scheduler has no clue about requirements for each node yet. This information is provided to RoStr in a pipeline definition. In this definition, almost everything that could be variable between compute systems and runs is defined.


# Specification of jobs

The most important variable definition in the file is the `PIPELINE` variable. This is simply a string naming all nodes in the pipeline, separated by spaces. If a pipeline has two nodes, NodeA and NodeB, these nodes should be saved as NodeA.sh and NodeB.sh (next to the pipeline definition file by default), and a `PIPELINE` specification can look like this:
```
PIPELINE='NodeA NodeB'
```
> Note that the `.sh` extension is left out.

RoStr looks for the nodes in the folder specified in the variable `DIR_NODES`. To make it look in the right folder, you can fill the variable pointing toward your node directory: 
```
DIR_NODES=$DIR_BASE/pipelines/pipelineA/
```
> Note: By default RoStr looks for nodes files directly next to the (first) pipeline definition file.

> Note: `DIR_BASE` is a variable set by RoStr, and is the path to the location RoStr currently resides in. Anything shown here is thus relative to `your/path/to/rostr/`.

When RoStr loads a pipeline, it does a somewhat limited sanity check of the pipeline: It checks if the pipeline, in the order provided, satisfies the requirements set for all nodes using their `requires` and `provides` lines. If NodeB has a dependency on NodeA, the order of the pipeline shown above does not work, and RoStr stops before running a single job.


# Specification of tools and files

As some schedulers are more picky than others on paths to specific files and executables, it is safer to make sure everything has the full path in a variable. Hence, we explicitly export variables with the full path to their respective tool.

For external tools, I made it a habit to put them in a variable starting with `TOOL`. For example, here is the definition of `TOOL_RSCRIPT` with the full path to the executable, and the definition for `TOOL_BEDTOOLS` which happens to be set in my `PATH` variable.

```
export TOOL_RSCRIPT=path/to/bin/Rscript 
export TOOL_BEDTOOLS=`realpath bedtools`
```

When a set of (custom) scripts in a different language are required, I put them under variables starting with `SCRIPT_` and try to collect them in a folder along with the pipeline:

```
export DIR_SCRIPTS=$DIR_NODES/scripts/
export SCRIPT_RPKM=$DIR_SCRIPTS/rpkm.R
export SCRIPT_ANNOPEAKS=$DIR_SCRIPTS/annotate.R
export SCRIPT_DESEQ2=$DIR_SCRIPTS/deseq2.R
```
> Note: If multiple files have a parent folder in common, use a variable to save needing to replace all of them.

> Note: I believe we could use `set -a` before the variable specification to enable exporting all variables, but explicitly using export does make you realize what you are doing.

And for files that stay the same over different runs of the same pipeline, such as a reference genome, I use `FILE_` as prefix:
```
export FILE_REF=path/to/hg19.fa
```

# Specification of scheduler information

Although one may expect the scheduler settings per node to be inside the node, they are in the pipeline specification for RoStr. Moving from one HPC to another would require changing all the nodes otherwise, while this approach allows us to change all these settings in one location. 

Currently I try to support these options:
- cores
- memory
- array
- wtime

Specifying them is done through a little variable naming magic: start the variable with `ARGUMENTS_` and attach the node name (without `.sh`) to it. Enter the options and values as words connected with a `:`.

For example:
```
ARGUMENTS_NodeA='wtime:01,00,00'
```
This statement tells the scheduler that NodeA will take 1 hour to run.

You may specify multiple options in a string, separating them with a space:
```
ARGUMENTS_NodeB='wtime:04,00,00 memory:16G array:1-10,2 cores:4'
```
This statement tells the scheduler that NodeB should be an array job with numbers 1-10 but skipping every other number, and each job will take 4 hours, 16G of RAM, and require 4 cores.

If something is not specified, or the node name has no specification at all, RoStr will not fill in anything and end up submitting the node using the scheduler defaults.

> Note: I'll keep this specification approach until I find a nicer way of communicating this information to the schedulers.
