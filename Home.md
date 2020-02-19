# Overview

The tutorials below demonstrate the main ConsHMM functionalities. 

Since ConsHMM was built on top of [ChromHMM](https://github.com/jernst98/ChromHMM), we recommend referencing the [ChromHMM User Manual](http://compbio.mit.edu/ChromHMM/ChromHMM_manual.pdf) for additional details regarding the underlying ChromHMM functions. 

## Tutorials

* ConsHMM Segmentation Tutorials:
    * [Reference-based ConsHMM Segmentation Tutorial](https://github.com/ernstlab/ConsHMM/wiki/ConsHMM-Segmentation-Tutorial): how to learn a ConsHMM model and produce a segmentation of the reference genome from a multiple sequence alignment, demonstrated using the hg19 Multiz 100-way alignment from the original ConsHMM paper (Arneson and Ernst, _Communications Biology_, 2019).
    * [Allele-specific ConsHMM Segmentation Tutorial](https://github.com/ernstlab/ConsHMM/wiki/Creating-allele-specific-ConsHMM-annotations): how to create an allele-specific ConsHMM segmentation, using a learned model, demonstrated using the hg38 Multiz 100-way alignment

* [External Enrichments Tutorial](https://github.com/ernstlab/ConsHMM/wiki/Computing-Enrichments-For-External-Annotations): how to compute the enrichment of the the states in a genome segmentation for other external annotations.