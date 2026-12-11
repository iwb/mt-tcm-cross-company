# Methods for Cross-Company Training of Milling Tool Wear Monitoring Models
**⚠️ Note**
The associated research article for this repository is currently under review or not yet published. Information such as the README, DOI, license, and links will be updated after the article is published.

<!--
---------------------------------------------------------
TOC
---------------------------------------------------------
-->
## Table of Contents
- [Contact](#contact)
- [Introduction](#introduction)
- [Resources](#resources)
- [Usage Instructions](#usage-instructions)
- [Citation](#citation)
- [License](#license)


## Contact
### Contact Details
Corresponding author: Daniel Piendl

Institutional email: daniel.piendl@iwb.tum.de


### Useful Links
- **[Visit our other repositories](https://iwb.github.io)**  
Explore more tools and resources from our research institute.

- **[Visit our institute for more information](https://www.mec.ed.tum.de/en/iwb/homepage/)**  
Learn more about our research and ongoing projects.


<!--
---------------------------------------------------------
Introduction
---------------------------------------------------------
-->
## Introduction
> **⚠️ Note** Updated after the publication of the research article

This repository contains the code to train and evaluate tool condition monitoring (TCM) models for milling on data pooled from multiple companies. It addresses three challenges of cross-company collaboration:

1. **CH1 – Data distribution discrepancies (domain generalization)**: The operating conditions (e.g., tool diameter and feed per tooth, or machine descriptors) are supplied to the model either not at all, broadcast as additional input channels at every time step, or concatenated with the sequence representation before the prediction head. They are combined with the training strategies empirical risk minimization (ERM), group distributionally robust optimization (GroupDRO), cross-domain manifold mixup, and stochastic weight averaging densely (SWAD).
2. **CH2 – Missing model inputs (missing sensor robustness)**: A central model trained with randomly removed sensor groups (default), masking with availability indicators, an expert model with one uncertainty-aware expert per sensor group, and a gated group fusion of separately encoded sensor groups.
3. **CH3 – Wear labeling inconsistencies (mixed-label learning)**: Training on tools with continuous wear measurements together with tools with only binary wear states, using self-supervised pre-training, a hinge-loss constraint, or multi-task learning with an additional classification head.

The methods are evaluated with a long short-term memory (LSTM) network on two milling datasets, the *iwb* dataset (18 tools with six diameters and three feeds per tooth) and the IFW dataset (nine tools on three machine tools), as well as on the combination of both datasets. All comparisons are tested with Holm-corrected paired Wilcoxon signed-rank tests over the test tools.


<!--
---------------------------------------------------------
Research Article
---------------------------------------------------------
-->
### Related Research Work
This code is part of the research published in the following article:

**"Methods for Cross-Company Training of Milling Tool Wear Monitoring Models"**  
*Daniel Piendl, Charlotte Winkler, Laura Zinnel, Moritz Goeldner, Jannik Huellemann, Michael F. Zaeh*  
Submitted to the Journal of Intelligent Manufacturing.

For more details, please refer to the published article:  
[Link to the article](#)  
DOI: [Insert DOI here] 

### Abstract
The training of tool condition monitoring models requires large amounts of labeled data, which a single company often cannot provide. Pooling the data of multiple companies can increase the amount of available training data. However, companies use different machine tools, process parameters, and sensors, and they label the tool wear either as continuous values or as discrete states. Within this work, these challenges were derived from the literature, and methods from other areas of artificial intelligence were adapted to address them. These include methods for domain generalization, for the robustness against missing sensors, and for the learning on mixed continuous and binary wear labels. The methods were evaluated using a long short-term memory model on two milling datasets, one with varying tool diameters and feeds per tooth and one recorded on three different machine tools, as well as on the combination of both datasets. Supplying the operating conditions as additional model inputs improved the tool wear prediction for unseen process parameters, whereas none of the methods improved it for unseen machine tools. Training with randomly removed sensor groups made a single model robust against missing sensors, and a gated fusion of separately encoded sensor groups tended to further reduce the error. Binary wear labels only improved the model performance for the dataset recorded on multiple machine tools. Pooling both datasets only tended to benefit a company with few own labeled tools and heterogeneous processes, while a model trained only on the other dataset could not be transferred. Thus, collaborative tool condition monitoring requires methods which account for the differences between the participating companies.

### Acknowledgements
<!-- To-do (MUST HAVE if work has been funded): Add any funding acknowledgments -->


<!--
---------------------------------------------------------
Resources
---------------------------------------------------------
-->
## Resources
> **⚠️ Note** Updated after the publication of the research article
### 1. Feature extraction (`scripts/feature_extraction/`)
The scripts allow users to ...

### 2. TCM library (`src/tcm/`)
The Python package includes ...

### 3. Experiment scripts (`experiments/`)
The scripts reproduce the evaluations of the article ...

<!--
---------------------------------------------------------
Usage Instructions
---------------------------------------------------------
-->
## Usage Instructions
> **⚠️ Note** Updated after the publication of the research article
### Installation
1. Install Python 3.11 or newer and [PDM](https://pdm-project.org).
2. Clone the repository and install the dependencies with `pdm install` (PyTorch is installed as a CUDA 12.6 build; a GPU is recommended).
3. Run the tests with `pdm run pytest`.

### Running the evaluations
1. Place the feature pickles of both datasets in `data/processed/` (see `experiments/shared.py` and `experiments/shared_ifw.py` for the file names). 
2. Configure the evaluation in `experiments/shared.py` and at the top of the stage scripts (all settings are defined in code; no command-line arguments).
3. Run the stages from the repository root in order, e.g., `pdm run python experiments/stage1_features.py`, then `stage3_dg.py`, `stage4_missing_sensors.py`, `stage5_weak_supervision.py`, the `ifw_stage*` scripts, and `stage6_combined.py` / `stage6_breakeven.py`. The results are written to `experiments/artifacts/`.
4. Run `paired_tests.py`, `paper_figures.py`, and `paper_results_tables.py` to create the significance tests, figures, and tables.


<!--
---------------------------------------------------------
Citation
---------------------------------------------------------
-->
## Citation
> **⚠️ Note** Updated after the publication of the research article
If you use this repository or the tools for your research or industry projects, please cite the following article:

```bibtex
@article{Piendl_CrossCompanyTCM,
title = {Methods for Cross-Company Training of Milling Tool Wear Monitoring Models},
author = {Piendl, Daniel and Winkler, Charlotte and Zinnel, Laura and Goeldner, Moritz and Huellemann, Jannik and Zaeh, Michael F.},
journal = {Journal of Intelligent Manufacturing},
note = {Under review}
}
```


<!--
---------------------------------------------------------
License
---------------------------------------------------------
-->
## License
> **⚠️ Note** Updated after the publication of the research article
<!-- pyproject.toml currently declares MIT -->
This repository and its contents are licensed under the [License Name]. See the [LICENSE](./LICENSE) file for more details.


<!--
---------------------------------------------------------
Footer
---------------------------------------------------------
-->
---
For questions, suggestions, or collaboration opportunities, please contact the corresponding author or visit our [institute website](https://www.mec.ed.tum.de/en/iwb/homepage/).
