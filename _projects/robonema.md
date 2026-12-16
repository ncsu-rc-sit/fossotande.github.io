---
layout: post
title: Robonema
feature-img: "assets/img/background-color.png"
date: December, 15 2026
---
## Project Summary

This is an automated nematode identification project. Robonema lets lab technicians, farmers and researchers upload a microscope or field image and get back the nematodes it contains, each located and classified, in seconds. All inference runs on SAS Viya Cloud Analytics Services (CAS), using the SAS Viya Long-Term Support (LTS) releases; a web dashboard is the only thing users touch.

* **Model finetuning on the HPC**: Model is trained to identify and classify nematods. We have adapted MlFlow to manage the model training and track the champion model.

* **Data Collection and Preparation**: ETL pipeline is developed to collect data from the microscope, processed and stored in a dadicated storage, to be labelled and ready to use.

* **Inference system**: The existing SAS Viya compute environment is adapted to meet users and stakeholders inference needs. The dashboard is built as a template: branding, class labels, model name and result fields come from configuration, so the same stack can be redeployed for other image-classification projects on Viya



