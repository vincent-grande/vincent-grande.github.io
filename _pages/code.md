---
layout: page
permalink: /code/
title: code
description: A collection of the code used for producing the results of my papers.
nav: true
nav_order: 3
---

### Point-Level Topological Representation Learning on Point Clouds :potted_plant:

We provide a python package to compute node-level topological point features (TOPF) on point clouds.
TOPF aims to capture the relationship between the point and the global topology of the point cloud.
After installing `Julia`, you can install `topf` on Linux and macOS using

    pip install topf

[Code](https://github.com/vincent-grande/topf)
[Paper](https://proceedings.mlr.press/v267/grande25a.html)

### Topological Trajectory Classification and Landmark Inference on Simplicial Complexes

We develop a novel algorithm to learn the topology of the underlying network using landmarks from trajectory data. The paper appeared in the proceedings of the 2024 Asilomar Conference on Signals, Systems, and Computers.

[Code](https://gitlab.git.nrw/rwth-netsci/landmark-inference)
[Paper](https://doi.org/10.1109/IEEECONF60004.2024.10942887)
[arXiv](https://arxiv.org/abs/2412.03145)

### Disentangling the Spectral Properties of the Hodge Laplacian: Not All Small Eigenvalues Are Equal

We provide many cool tools to leverage and analyse the spectral properties of a family of Hodge Laplacians defined on a filtration of simplicial complexes on a point cloud. The paper appeared in the ICASSP 2024 proceedings.

<a href='https://gitlab.git.nrw/rwth-netsci/2024-disentangling-the-spectral-properties-of-the-hodge-laplacian'>Code</a>
<a href='https://doi.org/10.1109/ICASSP48485.2024.10446051'>Paper</a>
<a href='https://arxiv.org/abs/2311.14427'>arXiv</a>

### Topological Point Cloud Clustering (TPCC)

TPCC is a new method to cluster points in an arbitrary point cloud based on their contribution to global topological features. TPCC synthesizes desirable features from spectral clustering and topological data analysis and is based on considering the spectral properties of a simplicial complex associated to the considered point cloud.

TPCC appeared in the ICML 2023 proceedings.

<a href='https://gitlab.git.nrw/rwth-netsci/publication-2023-topological-point-cloud-clustering'>Code</a>
<a href='https://proceedings.mlr.press/v202/grande23a.html'>Paper</a>

### Non-Isotropic Persistent Homology (NIPH)

NIPH tracks changes in the PH diagram induced by changing the underlying metric of the point cloud to extract information on local orientations of point clouds.
NIPH was presented at LoG 2023 and published in the proceedings in 2024.

<a href='https://gitlab.git.nrw/rwth-netsci/publication-2023-non-isotropic-persistent-homology'>Code</a>
<a href='https://proceedings.mlr.press/v231/grande24a.html'>Paper</a>

### Black-Box Testing Liveness Properties of Partially Observable Stochastic Systems

We study black-box testing for stochastic systems and arbitrary ω-regular specifications, explicitly including liveness properties. We are given a finite-state probabilistic system that we can only execute from the initial state. We have no information on the number of reachable states, or on the probabilities; further, we can only partially observe the states. The only action we can take is to restart the system.

This paper appeared in the ICALP 2023 proceedings.

<a href='https://gitlab.git.nrw/rwth-netsci/restarting-markov-chains-experiments/'>Code</a>
<a href='https://doi.org/10.4230/LIPIcs.ICALP.2023.126'>Paper</a>

