# Neural networks for high-mass tt̄ resonances at ATLAS

> Bachelor's thesis in Physics (work in progress) at the University of Valencia. Signal extraction of high-mass Z′ → tt̄ resonances with neural networks, in the context of the ATLAS experiment at CERN.

**Status:** early stage. The topic is set, and I am reading prior work and exploring the data. No results yet. This repo will grow as the work does.

*This is an independent student project. It is not an official ATLAS result and is not endorsed by the ATLAS Collaboration. It is supervised by researchers from the Instituto de Física Corpuscular (IFIC, CSIC–University of Valencia) and from the Spanish National Research Council (CSIC).*

## The problem

Beyond-the-Standard-Model theories often predict heavy particles that decay to a top–antitop pair (tt̄). The benchmark here is a **Z′** with mass between **2 and 4 TeV**. The task is a binary classification: separate the **Z′ → tt̄ signal** from **Standard Model backgrounds** (dominated by SM tt̄), using neural networks and hyperparameter optimisation.

At these masses the tops are strongly *boosted*. Their decay products come out collimated and can merge into a single large-radius jet, so **jet substructure** matters and classification gets harder.

I study two decay channels:

- **Semileptonic:** one W → ℓν, the other W → qq̄′. 
- **Fully hadronic:** both W → qq̄′. 

## Questions I want to answer

- How do neural networks perform across the 2–4 TeV range, and does performance degrade at the highest masses as reported for tree-based methods in earlier work?
- If it degrades, is that a physical effect (the boosted regime) or a limit of the dataset (few substructure variables, limited statistics)?
- Can the network uncertainties (architecture, training, functional form) be estimated systematically?
- Does a network parametrised in the Z′ mass help?

## Data

Public simulated samples of the **DarkMachines** LHC simulation project: Z′ signal ([to be confirmed: technicolour model, at 2, 2.5, 3, 3.5 and 4 TeV]) and Standard Model background processes (tt̄, W/Z + jets, multijet, single top, among others). Each event contains the 4-momenta of the most energetic objects (jets, b-jets, leptons, photons) and the missing transverse energy. 

The data files (~66 GB) are not stored in this repo. [Where to get them: ]

## Plan

1. Explore the dataset and analyse the different variables.
2. Build neural-network classifiers per mass point.
3. Tune hyperparameters and study the performance as a function of mass.
4. Estimate systematic uncertainties of the network.

## What will appear here

- `LOG.md`: dated progress notes.
- Exploration notebooks and plots with relevant comments. 
- Training code and configs.
- Notes on the literature.

## About

Student work in progress. Everything here is draft-quality and may be wrong or subject to change. Corrections and pointers to related work are welcome through issues.


## References

- P. Baldi, K. Cranmer, T. Faucett, P. Sadowski and D. Whiteson, *Parameterized neural networks for high-energy physics*, Eur. Phys. J. C 76 (2016) 235, [arXiv:1601.07913](https://arxiv.org/abs/1601.07913).
- [Dataset reference: ]
