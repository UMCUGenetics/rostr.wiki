# The idea

RoStr started out as a second version of a pipeline framework I previously developed at VUmc. The pipeline back then had some severe limitations, and the scheduler and pipeline definitions were not as separated as I liked. RoStr solved a lot of the limitations, and increased the frameworks abilities severly. 

Basically, I had one main goal: create a simple pipeline framework that has as little dependencies as possible, while supporting as many compute systems as possible.
Seeing how similar job descriptions for different HPC schedulars are, it seems obvious that these are the simplest way of defining them. Hence, job descriptions were kept very similar. 

For this project, I choose to work in Bash. In Bash 3.x more specifically, as Bash 4.x is not available by default on many systems. This brings severe limitations, especially compared to other languages. However, requiring another language (I'd pick Python) would bring a dependency, and an unnecessary layer of possible debugging between the framework and the pipeline. Any pipeline ends up creating a command that is, actually, just Bash again. 

Because of this, I decided to go with a fairly transparent approach (at least all the variables and logic are in the same language), and I believe this is easier to learn to work with than a new 'workflow' language that requires special interpreters and layers upon layers of things that can go wrong.