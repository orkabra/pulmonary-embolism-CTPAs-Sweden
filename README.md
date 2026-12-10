# Trends and Sex Differences in the Usage and Yield of Computed Tomography Angiography in the Diagnostics of Pulmonary Embolism

Accepted for publication in European Journal of Radiology.

[Paper](link) · [Citation](#citation)

> **Note on data:** The data used in this study contains sensitive patient information and cannot be shared. 
This repo contains the code for the fine-tuning of two language models.

## Overview
We dealed with two separate binary classification tasks. The information was contained in free-text variables.
Folder ```1.Indication```, contains the code for the Indication task, for identifying Pulmonary Embolism (PE) indication from referrals 
to radiology departments accross Ragion Stockholm. 
Folder ```2.Findings```, contains the code for the Findings task, for identifying any PE findings from radiology reports.
The public workflow ends with examination-level predictions.

The labelled data was split into the training set (70%), test set (20%) for development and the validation set (10%) was used as a hold-out set. 

## Repository structure
```       
├── 1.Indication/
│   ├── 1.training_bert_indikation.ipynb    # fine-tuning of a Bert model
│   └── 2.training_belt_indikation.ipynb    # fine-tuning of a BELT model 
│   └── 3.indikation_wa_formula.ipynb       # find a weighted average 
│   └── 4.weighted_average_indikation.ipynb # applying the weighted average on the inferrence dataset
│   └── 5.rule_based_indikations.ipynb      # regex for catching some obvious PE indications that were missed
├── 2.Findings/
│   ├── 1.training_bert_fynd.ipynb        # fine-tuning of a Bert model  
│   └── 2.training_belt_fynd.ipynb        # fine-tuning of a BELT model  
│   └── 3.fynd_wa_formula.ipynb           # find a weighted average 
│   └── 4.weighted_average_fynd.ipynb     # applying the weighted average on the inferrence dataset
└── README.md
```


## Citation
(BibTeX)
