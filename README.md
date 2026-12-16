
## Environment Setup

The project was developed using Python within a Conda environment. 
The `environment.yml` file contains the dependencies required 
to reproduce the experiments.

### 1. Create and activate the environment

```bash
conda env create -f environment.yml
conda activate gpt-2-colour-research
```

### 2. Run the notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `DS4440_Final.ipynb` and run all cells in order to reproduce 
the experiments, results and visualisations presented in 
the final report.

### 3. Additional Notes

- An internet connection is required for the initial download 
  of the pretrained GPT-2 model from Hugging Face.
- No additional model training or fine-tuning is required.
- All experiments use a fixed random seed of 42.
- The required CSV datasets should be located in the same 
  directory as the notebook.
