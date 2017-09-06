RoStr's main executable is `rostr.sh`. It expects at least three additional arguments: input, output, pipeline. Additionally, it may take more pipelines, and even define variables, allowing users to override settings specified in the pipeline.


# Normally

Running RoStr in the most barebone way:
```
./rostr path/to/input path/to/output_dir ./pipelines/your/pipeline.sh
```

The output directory will be created upon running RoStr if necessary.


# Specification override



## Folder and file structure

## config
To ensure RoStr can be ran again with the exact same settings