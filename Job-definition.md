Every step in a pipeline, a job, is defined much like most scheduler systems do. Every file contains 1 step in the pipeline, and shall be ran in one go whenever its predecessor steps have been completed. 
Currently, no error checking is done at the end of every step, so jobs may also 'fire' when a previous step has crashed. Usually this has little side effects, as that means the scheduler will try to run and fail any subsequent jobs in the pipeline.

In the scope of this pipeline, it's easier to think of a graph with nodes rather than a pipeline with jobs, hence from this point on jobs will be referred to as nodes.

Every node is saved as a seperate shell script, and will be found by RoStr as such. Be sure to give nodes `.sh` as extension.


# #RS: Provides, Requires, Wide

Usually at the top of a node file (because that is a good habit), a little bit of information for RoStr is added to tell what previous node this node is dependent on. Similar to adding scheduler specific options (#$ for SGE, etc), these lines start with #RS, allowing RoStr to grep these lines. Options are:
- provides
- requires
- widenode


Both `provides` and `requires` require specification of at least one word. Multiple words can be specified by separating them with a space. These words are arbitrary single word descriptions to link outputs and inputs together in the pipeline. 


Using `provides`, we can describe a node what a node produces. For example, moving from unmapped input data to mapped output data, we could specify:
```
#RS provides mappedBam
```
RoStr keeps track of which nodes can provide what output, and uses it to determine dependencies using the `requires` option in any subsequent nodes.
For example, when the mapped data is used in a node that does SNP-calling this new node could have this specification:
```
#RS requires mappedBam
```
When both the above statements are implemented, the second node (the SNP-caller) becomes dependent on the first node (the mapper)

When a node has a word in `requires` that is not satisfied by any other node, RoStr will determine the pipeline is impossible to run, and will fail. 


When multiple samples are analysed, it makes sense to do their independent analyses simultaneously where possible. For example, for three samples the raw data has to be mapped, but SNP-calling happens on all mapped data at once. To tell RoStr to wait until all samples have been processed to the point this step can run, add the `widenode` option to the node:
```
#RS widenode
```
This specification requires no additional words. Whenever `widenode` is specified in a node, RoStr ensures this node will only start when the preceding node is finished for all samples in the run. Subsequent single sample nodes will start the usual way again when the `widenode` is finished.

Together, a pipeline where the first node is independent per sample, and the second node depends on the first node output of every sample, could look like this:

`NodeA.sh`:
```
#RS provides mappedBam

...
```

`NodeB.sh`:
```
#RS provides snpCalls
#RS requires mappedBam
#RS widenode

...
```

This setup runs NodeA simultaneously for all samples. Only when all NodeA instances are finished, NodeB will start.

> Note: When one of these specifications is not useful for the job (i.e. it is not dependent on a previous job or provides only final output data), the line can be left out.

> Note: While writing the wiki I feel the `provides`/`requires` approach is more of a burden than a blessing in the current form, perhaps using only `requires` and specifying the node name it depends on is easier.

# Commands

Running tools and commands in a node is done using standard Bash. As the node is executed as a Bash script, anything Bash can do is available to you within the node. If another language is needed, write the script in a seperate file and call that from the Bash script. This forces using alternate languages in scripts as a set of tools, rather than entangling the pipeline with them.

To ensure portability of the pipline, never use hard coded paths or tools in the nodes. Instead, use variables for anything that can possibly change, and use some naming convention to understand what is what. For example, use `$TOOL_SAMTOOLS` to refer to samtools rather than a direct path or assuming the executable can be found in the current path. The actual definition of this variable is done in the pipeline definition, and can then easily be overridden when moving to another compute system.

Additional variables that may change from one run or system to another are also to be put into a variable defined elsewhere, to minimize the required changes to the nodes. Basically you should only hard code parts of a command that will not change unless the tool that is called receives a major update.

Files that are used for multiple runs can also be defined in such variables: instead of the path to a reference file, use `$FILE_REF` instead.

RoStr provides predefined variables at runtime that contain the path and basename to run specific files. Tools can use these variables to find the right paths. Mainly, `$FILE_INPUT` points directly to the input file (for that sample), while `$FILE_OUTPUT` points to the basename of the output files. Using extensions of this string, filetypes and node specifics can be specified.

For example, this is a very clean and non-hardcoded way of calling `samtools idxstats` in a node:
```
$TOOL_SAMTOOLS idxstats \
	$FILE_INPUT \
	> $FILE_OUTPUT.idxstats.txt
```

To access the output file created here in a subsequent step, one can use `$FILE_OUTPUT.idxstats.txt` again as RoStr will point to the exact same file.

> Note: The $FILE_INPUT variable is subject to change. There is likely a better solution available using symlinks in the output folder.
