# Chem 277A Final

### 1. Clone the repository

```bash
git clone git@github.com:aristjacques/chem-277a-finalproject-mlasj.git
cd chem-277A-finalproject-mlasj
```

### 2. Set up the Conda environment

##### Create the environment using the provdied environment.yml:

```bash
conda env create -f environment.yml
```

##### Activate it:

```bash
conda activate lung-cancer
```

##### If the environment has been previously created while environment.yml has been updated:

```bash
conda env update -f environment.yml --prune
```

### 3. Run the project

The implementation of our project lies under `lunder_cancer_prediction_walkthrough_final.ipynb` of which includes the complete workflow. 

### Data
Lung cancer prediction dataset: [link](https://www.kaggle.com/datasets/thedevastator/cancer-patients-and-air-pollution-a-new-link)