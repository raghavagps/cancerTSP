# CancerTSP: Thyroid Cancer Stage Prediction & Analysis

**CancerTSP** is a specialized web-based platform designed for the stage prediction and analysis of Papillary Thyroid Carcinoma (PTC) using RNA expression data.
It leverages RNA-Seq FPKM values to provide critical insights into the status of tissue samples, helping to distinguish between cancerous and normal tissues, as well as early and late stages of cancer.

**Web Server:** https://webs.iiitd.edu.in/raghava/cancertsp/index.php

Data can be found in the release section of Github.

This dataset can also be found on Zenodo at https://doi.org/10.5281/zenodo.20116328


## About the Platform

Papillary Thyroid Carcinoma (PTC) is the most common type of thyroid cancer. Determining the stage of a tumor is essential for selecting the appropriate treatment strategy. CancerTSP provides a centralized
repository of tools to analyze genomic data from The Cancer Genome Atlas (TCGA) and predict the pathological state of PTC samples based on signature RNA transcripts.

The platform utilizes:

* **Genomic Data:** RNA-Seq FPKM values from TCGA-THCA datasets.
* **Signature Transcripts:** Specifically identified sets of mRNAs and RNA transcripts that serve as biomarkers for cancer progression.


## Key Features

### 1. Cancer v/s Normal Prediction

This module allows users to determine whether a liver tissue sample is cancerous or normal based on its genomic expression profile.

* **Input Requirement:** Users must provide FPKM values for **5 signature protein-coding mRNAs**, including their Ensembl IDs.
* **Function:** Predicts the status of the sample with high precision to assist in initial diagnosis.

### 2. Early stage v/s Late stage Prediction

This primary module is designed to predict the specific stage of a PTC tissue sample, helping clinicians understand the disease's progression.

* **Input Requirement:** Users provide FPKM values for signature RNA transcripts. The module supports two options:
* **36 RNA transcripts** signature.
* **37 protein-coding RNA transcripts** signature.


* **Function:** Classifies the patient's cancer status into either Early or Late stage based on the provided expression data.

### 3. Analysis Tool

The analysis module facilitates the exploration of specific genes within the TCGA dataset to understand their role in thyroid cancer.

* **Gene Analysis:** Users can check their genes of interest to see how they are expressed across TCGA samples.
* **Classification Capability:** Evaluates the capability of specific transcripts to classify samples into Early vs. Late stages.
* **Statistical Significance:** Provides a **p-value** to indicate whether there is a significant difference in the expression of a transcript between the early and late stages of PTC (THCA).


## Integrated Modules

* **Prediction Module:** Predicts the pathological state (Normal, Early, or Late stage) of a sample using pre-trained models.
* **Genomic Analysis:** Allows for the study of RNA transcript expression levels in the context of thyroid cancer progression.
* **Ensembl ID Mapping:** Facilitates the use of standard Ensembl identifiers for accurate data input and retrieval.


## Applications

* **Clinical Decision Support:** Assisting in the classification of PTC samples to guide therapeutic planning.
* **Biomarker Validation:** Enabling researchers to validate the predictive power of specific RNA transcripts in thyroid cancer.
* **Genomic Research:** Analyzing significant differences in gene expression to discover novel drivers of cancer metastasis.


## Contact & Authors

**Prof. Gajendra P. S. Raghava** (Corresponding Author)

raghava@iiitd.ac.in

Department of Computational Biology, Indraprastha Institute of Information Technology (IIIT Delhi), New Delhi, India.


## Support

CancerTSP was developed with infrastructure and facility support from **IIIT-Delhi**. The platform integrates data from **The Cancer Genome Atlas (TCGA)** to provide a robust resource for the scientific community.
