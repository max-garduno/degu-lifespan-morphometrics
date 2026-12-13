# Standardized lifespan phenotyping of *Octodon degus* for aging and Alzheimer's research

**Authors:** B. Maximiliano Garduño, Layla Mariela Harvey, Megan Jeide, Satya Govindarajan, Yuta Sato, Tiago Osinalde, Todd C. Holmes, Carolyn Bauer, and Xiangmin Xu

## Overview

This repository contains the datasets and associated model-fitting code for our manuscript, *Standardized lifespan phenotyping of Octodon degus for aging and Alzheimer's research*.

The Jupyter notebook reproduces the lifespan morphometric trajectories and associated statistical analyses for the following measurements:

- Body weight
- Anogenital distance
- Body length
- Abdominal circumference
- Tail length
- Tarsus length
- Head size

## Repository contents

| File | Description |
| --- | --- |
| `Degu_Master_Dataset.xlsx` | Master dataset containing the phenotypic and morphometric measurements presented in the manuscript. |
| `degu-lifespan-morphometrics.ipynb` | Jupyter notebook for reproducing the lifespan morphometric trajectories and associated growth model analyses. |
| `requirements.txt` | Python package dependencies and versions. |
| `LICENSE` | MIT License for the analysis code. |

## Installation

The analyses were performed using Python 3.9.7 in Jupyter Notebook. The required Python packages can be installed using:

```bash
pip install -r requirements.txt
```

## Reproducing the analyses

1. Clone or download this repository.
2. Install the required Python packages.
3. Ensure that `Degu_Master_Dataset.xlsx` and `degu-lifespan-morphometrics.ipynb` are located in the same directory.
4. Open the notebook in Jupyter.
5. Run all cells sequentially to reproduce the morphometric trajectories and associated growth parameter summaries.

Random seeds are specified within the notebook to facilitate reproducibility of the uncertainty estimation procedures.

## Citation

If you use the dataset or analysis code in your research, please cite the associated manuscript:

Garduño BM, Harvey LM, Jeide M, Govindarajan S, Sato Y, Osinalde T, Holmes TC, Bauer C, Xu X. Standardized lifespan phenotyping of *Octodon degus* for aging and Alzheimer's research.

## License

The analysis code is distributed under the MIT License. See `LICENSE` for details.