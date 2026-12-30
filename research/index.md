---
layout: default
title: Research
---

The SCAMs@bristol research group is principally a *method-development* group, working to improve molecular simulation and establish neutron scattering as a validation of molecular simulation; this work brings together chemistry, physics, and applied mathematics.
Currently, our work is focused on two (interlocking) areas:

## Validating Simulations

Neutron scattering is an excellent tool for studying the structure and dynamics of molecular systems.
Neutrons are sensitive to the positions and motions of atoms, including light elements such as hydrogen, and probe length-scales from ångströms to nanometres and time-scales from femtoseconds to nanoseconds.
These are the same length- and time-scales accessible to molecular dynamics simulation.
This makes neutron scattering ideally suited to testing simulations, which are only as good as the force field that drives them, whether that is a classical potential model or a machine-learned force field trained on quantum-chemical data.
The scattering can be calculated directly from a simulated trajectory by Fourier transforming the correlated time series of atomic positions, and we have developed [numerical and analytical strategies to propagate correlated uncertainties through the discrete Fourier transform](http://arxiv.org/abs/2611.12359), available in the [fourierror](https://github.com/scams-research/fourierror) package, so that the uncertainty in the simulation is carried through this calculation.

However, turning this into a rigorous test is far from straightforward.
The comparison is affected by instrument resolution, data reduction, and, in particular, the analytical model used to interpret the experimental data. 
Conventional approaches fit simplified models to both the experiment and the simulation and compare the resulting parameters, but these models can hide or misrepresent the very differences we want to find.

We develop methodologies that allow simulation and experiment to be compared directly and quantitatively, with properly propagated uncertainties.
For example, we have shown that [using simulation to inform the Bayesian analysis of quasi-elastic neutron scattering](https://doi.org/10.1021/acs.jpclett.6c01399) recovers information about molecular motion that is lost with traditional fitting.
The aim is for neutron scattering to act as a quantitative benchmark: deciding whether a given force field, classical or machine-learned, reproduces the true structure and dynamics of a system, and guiding the development of better ones.

<center>
  <picture>
    <img src="/assets/img/lost-in-translation-toc.png" width="80%" alt="A benzene molecule with arrows indicating its spinning, tumbling, and translational motion, each linked to a histogram of the corresponding diffusion coefficient obtained from neutron scattering.">
  </picture><br>
  <small>
    Separating the translational and rotational motion of benzene with simulation-informed analysis of neutron scattering.
    <br>
    <br>
  </small>
</center>

## Analysing Simulations

A molecular simulation produces an enormous amount of data, but extracting a physical observable, and an honest estimate of its uncertainty, from that data requires careful analysis.
Many common analysis protocols are either statistically inefficient or quietly introduce errors, and we draw on ideas from maths and statistics, such as Bayesian regression, model selection, and directional statistics, to improve them.

For example, one of the most common quantities extracted from a simulation is the diffusion coefficient, and we developed a [physics-informed statistical model](https://doi.org/10.1021/acs.jctc.4c01249) for the mean-squared displacement that gives near-optimal estimates of the diffusion coefficient, with accurate uncertainties, from a single simulation.
This approach is implemented in the open-source package [kinisi](https://github.com/bjmorgan/kinisi), and we have since shown that the [uncertainty depends on the analysis protocol, not just the simulation data](https://doi.org/10.1016/j.ssi.2026.117249).
Analysing the motion of molecules, rather than atoms, raises a more fundamental problem: in a periodic simulation cell, even computing the centre of mass of a molecule is surprisingly subtle, so we have [compared approaches to this problem](https://doi.org/10.1063/5.0260928), including those based on the intrinsic mean from directional statistics, to establish how it can be done accurately.
Together, this work underpins our efforts to validate simulations, as a comparison with experiment is only meaningful if the uncertainty on the simulated quantity is known.

<center>
  <picture>
    <img src="/assets/img/wizard.jpg" width="80%" alt="A wizard suggesting that the dark art of the intrinsic mean is necessary for computing centre of mass">
  </picture><br>
  <small>
    Some aspects of improving accuracy feel like the dark arts. 
    <br>
    <br>
  </small>
</center>
