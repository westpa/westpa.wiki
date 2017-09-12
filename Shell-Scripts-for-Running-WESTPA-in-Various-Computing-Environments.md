== Example WESTPA simulations for slurm clusters ==

==== [[Unfolding of Protein A using Amber16 on H2P cluster GPUs|https://github.com/ajd98/proteinAUnfoldWE]] ====

Author: Alex DeGrave

Contact: [mailto:ajd98@pitt.edu?Subject=ProteinAUnfoldingExample ajd98@pitt.edu]

Description: Unfold a variant of protein A using WESTPA along with Amber16 on GTX 1080 gpus, on the University of Pittsburgh's H2P cluster. This demonstrates how to make sure each WESTPA worker process uses a separate GPU, as well as how to use WESTPA on multiple nodes (though you will need to increase the number of nodes in the submission script).  