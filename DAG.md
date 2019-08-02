## Directed Acyclic Graph
 
"The application of a rule to generate a set of output files is called job. For each input file of a job, Snakemake again (i.e. recursively) determines rules that can be applied to generate it. This yields a directed acyclic graph (DAG) of jobs where the edges represent dependencies."
*Taken from: [Snakemake Tutorial](https://snakemake.readthedocs.io/en/stable/tutorial/tutorial.html)*

This DAG can be generated using the *--dag* flag as exemplified in the following command

`snakemake --configfile config.yaml --dag  | dot -Tpng > dag.png      `

Here under you can see the DAG for a multiple library RUN, please notice how each library is preprocessed individually and OTU analysis is carried together.
                                                                                         
![dagPhy](https://user-images.githubusercontent.com/19544446/62359348-e8bb2e80-b516-11e9-8304-7662c200cef5.png)
