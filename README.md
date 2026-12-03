# Multiplexing microfluidic droplets - Deep Learning

### Research Group Applied Systems Biology

**Contributions:** Arjun Sarkar, Carl-Magnus Svensson

**Head:** Prof. Dr. Marc Thilo Figge

**Department:** Applied Systems Biology  
**Institute:** Leibniz Institute for Natural Product Research and Infection Biology (Hans Knöll Institute, HKI)

**Address:**  
Adolf-Reichwein-Straße 23  
07745 Jena, Germany

**Website:**  
[Applied Systems Biology](https://www.leibniz-hki.de/en/applied-systems-biology.html)

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for full details.




## Background

This project provides the analysis code for a multiplexed antibiotic susceptibility testing platform using droplet-based assays. It combines image-based detection of bacterial growth in microfluidic droplets with machine learning to rapidly assess multiple antibiotic conditions in parallel. Convolutional neural networks (CNNs) are used to analyze angle-resolved scattering (ARS) images from thousands of droplets and estimate bacterial growth levels. The codebase also includes statistical analysis routines to determine whether bacteria are susceptible or resistant to each antibiotic by comparing growth in treated versus control droplets.

The code was used to calculate results that are detailed in Graf M, Sarkar A, Svensson CM, Munser AS, Schröder S, Müller E, Hengoju S, Figge MT, Rosenbaum MA# (2026) Multiplexed, rapid phenotypic antibiotic susceptibility testing based on angle-resolved light scattering imaging of microfluidic droplets. J Adv Res 84, 405-414. https://doi.org/10.1016/j.jare.2025.09.047. Release v1.0.0 was used to produce all results seen in that publication.

## Repository Overview

1.Exposure_time_comparison

Contains notebooks exploring the effect of imaging exposure time on droplet data. These notebooks perform clustering analyses on droplet images captured at different camera exposure settings (e.g. 100ms, 200ms, 400ms, 800ms) to evaluate how exposure duration influences the quality of signal and data clustering.

2.Falsely_triggered_image_removal

Includes notebooks for handling and filtering out invalid droplet images. This section covers data augmentation and training of a CNN classifier (based on EfficientNet) to identify falsely triggered images (erroneous detections with no actual droplet or cell present). It then applies the trained model to various datasets (including dilution series and multiple multiplexed experiments) to remove spurious images, ensuring that only valid droplet images proceed to analysis.

3.Singleplexing_training

Holds code for training the core deep learning regression model on single-condition data. Using droplet experiments where only one antibiotic condition is present (singleplex), these notebooks train a CNN to predict quantitative bacterial growth metrics (such as cell concentration or growth value) from ARS images. The model training process includes merging data from different settings (e.g. images taken at different exposures) to build a robust predictor, and also evaluates the model’s performance on held-out test data (for example, testing on images from a specific exposure setting).

4.Multiplexing_testing

Contains analysis notebooks for full multiplex experiments. Here, the previously trained regression model is applied to droplet data from experiments with multiple antibiotic conditions mixed together. The folder is organized into subdirectories named by experiment date (e.g. 20240115, 20240201, etc.), each containing a notebook that loads the droplet images from that experiment, uses the CNN model to estimate growth in each droplet, and assigns the corresponding antibiotic condition (via fluorescence code matching). This yields growth distributions for each antibiotic condition in a single combined experiment.

Statistical Analysis

Provides R Markdown scripts to statistically analyze the output of the multiplex experiments. These scripts take the model-predicted growth results and perform calculations to determine antibiotic susceptibility. They compare the growth distribution of each antibiotic-treated droplet population to the control (no antibiotic) population, applying threshold-based metrics and probability calculations. The R code generates summary statistics (such as the probability that growth under each antibiotic is significantly lower than control) and visualizations like histograms and comparison plots. This helps infer which antibiotics the bacterial strain is susceptible or resistant to, and produces the final figures and results used in the associated study.

Lastly successful tested at R version 4.6.2 2026.11.0 Build 203

---
