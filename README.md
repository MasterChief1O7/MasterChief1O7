## Hi, I'm Ankit! 👋

Computational biologist moving into machine learning. During my PhD at IMBA (Vienna) I worked on two strands: GPU-scale molecular dynamics of DNA repair (RecA/RecN-driven homology search) and genomics data processing and analysis (Hi-C/Micro-C, PRO-cap, variant calling). Now I want to apply these skills to broader problems in human disease and genetics.

### What I work with
- **Simulation:** HOOMD-blue (custom actions and a C++ plugin), runs of 10k–500k particles on multi-GPU HPC clusters
- **Genomics:** Snakemake, samtools, bcftools, bowtie2, MACS2, deepTools, cooler, pairtools
- **Engineering:** Python (NumPy, SciPy, Numba), C++, pytest, GitHub Actions CI, conda, SLURM/HPC
- **ML:** JAX and Optax, with models built from scratch (CNNs/ResNets, autoencoders and VAEs, RNNs/GRUs)

### Selected projects
| Project | What it is |
|---|---|
| [snakemake_pro-cap_pipeline](https://github.com/MasterChief1O7/snakemake_pro-cap_pipeline) | Snakemake workflow that calls divergent TSS pairs from Pro-cap data, merges replicates, annotates the pairs and makes QC plots. It is tested end-to-end against synthetic data with known planted pairs, and CI runs on every push. |
| [vbc_plugin](https://github.com/glab-vbc/vbc_plugin) | HOOMD-blue plugin that implements a custom interaction potential developed in our lab. I wrote the implementation and optimised its performance. *(Soft Matter, accepted)* |
| [jax_ml_tutorials](https://github.com/MasterChief1O7/jax_ml_tutorials) | Classic ML models written from scratch in JAX, from autodiff and regression up to CNNs, VAEs and GRUs, trained on MNIST, CIFAR-10 and Tiny Shakespeare. |
