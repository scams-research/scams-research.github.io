---
layout: default
title: Research
---

The SCAMs@bristol research group is principally a *method-development* group, working at the interface of chemistry, physics, and applied mathematics.
Currently, our work is focused on four (interlocking) areas:

## Things Moving

We are interested in understanding how and why atoms and molecules move in a chemical system, with a particular focus on liquid dynamics. 
This involves combining experiment and chemical simulation to probe the atomic and molecular motions. 
Specifically, we use (quasi-elastic) neutron scattering together with molecular dynamics simulations to produce experimentally-verified molecular movies. 
Recently, we have become particularly interested in ideas around collective motion, where the motion of one particle influences others.  

<center>
  <picture>
    <img src="/assets/img/diffusion.png" width="50%" alt="A bunch of particles with one particle moving in a specific direction and another announcing ‘Wait! We are coming too.’">
  </picture><br>
  <small>
    Particles may influence each other to affect their motion. 
    <br>
    <br>
  </small>
</center>

## Validating Simulations

Molecular dynamics simulations are only as good as the force field that drives them, whether that is a classical potential model or a machine-learned force field trained on quantum-chemical data.
Neutron scattering is uniquely well suited to testing these models: neutrons probe the same length- and time-scales as a simulation, and the scattering can be calculated directly from a simulated trajectory.
However, turning this into a rigorous test is far from straightforward.
The comparison is affected by instrument resolution, data reduction, and, in particular, the analytical model used to interpret the experimental data. 
Conventional approaches fit simplified models to both the experiment and the simulation and compare the resulting parameters, but these models can hide or misrepresent the very differences we want to find.

We develop methodologies that allow simulation and experiment to be compared directly and quantitatively, with properly propagated uncertainties.
For example, we have shown that [using simulation to inform the Bayesian analysis of quasi-elastic neutron scattering](https://doi.org/10.1021/acs.jpclett.6c01399) recovers information about molecular motion that is lost with traditional fitting.
The aim is for neutron scattering to act as a quantitative benchmark: deciding whether a given force field, classical or machine-learned, reproduces the true structure and dynamics of a system, and guiding the development of better ones.

<center>
  <picture>
    <img src="/assets/img/qens.png" width="80%" alt="A two-panel comic. The first panel shows quasi-elastic neutron scattering data and says 'QENS is an excellent tool to probe diffusion...'. The second panel shows the equations for the intermediate scattering function and the mean-squared displacement and says '...and the mathematics to calculate QENS from simulation are familiar.'">
  </picture><br>
  <small>
    Neutron scattering and simulation share the same underlying mathematics.
    <br>
    <br>
  </small>
</center>

## Analysing Simulations

A molecular simulation produces an enormous amount of data, but extracting a physical observable, and an honest estimate of its uncertainty, from that data requires careful analysis.
Many common analysis protocols are either statistically inefficient or quietly introduce errors, and we draw on ideas from maths and statistics, such as Bayesian regression, model selection, and directional statistics, to improve them.

- **Diffusion coefficients**: we developed a [physics-informed statistical model](https://doi.org/10.1021/acs.jctc.4c01249) for the mean-squared displacement, which gives near-optimal estimates of the diffusion coefficient and accurate uncertainties from a single simulation. This is implemented in the open-source package [kinisi](https://github.com/bjmorgan/kinisi), and we have shown that the [uncertainty depends on the analysis protocol, not just the simulation data](https://doi.org/10.1016/j.ssi.2026.117249).
- **Centre of mass**: computing the centre of mass of a molecule in a periodic simulation cell is surprisingly subtle. We have [compared approaches to this problem](https://doi.org/10.1063/5.0260928), including approaches based on the intrinsic mean from directional statistics, to establish how it can be done accurately.
- **Fourier transforms**: many quantities compared with experiment, including scattering functions and spectra, are obtained by Fourier transforming a correlated time series. We have developed [numerical and analytical strategies to propagate correlated uncertainties through the discrete Fourier transform](http://arxiv.org/abs/2611.12359), available in the [fourierror](https://github.com/scams-research/fourierror) package.

Together, these underpin our work on validating simulations: a comparison with experiment is only meaningful if the uncertainty on the simulated quantity is known.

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


## Better Chemistry

The goal of any chemical measurement is to gain some insight into a physical observable. 
However, the process of making a measurement is a [noisy channel](https://en.wikipedia.org/wiki/Noisy-channel_coding_theorem), i.e. there is information loss in the measurement process. 
This means that our data will not contain all of the information that is present in the original observable.
The goal of any data analysis is then to try and reconstruct the physical observable (to decode the signal, in information parlance), leading to a fuzzy, noisy estimate.
We work with traditional chemists to take advantage of data science methods to improve their reconstruction and, therefore, get a better understanding of their observable. 

<picture>
  <source srcset="/assets/img/noisy_channel.png" media="(prefers-color-scheme: dark)">
  <img src="/assets/img/noisy_channel_light.png" alt="A graphic of a 'noisy channel' showing a flame being turned by measurement into data (1s and 0s) and then being turns back into a fuzzy representation of the flame by the analysis.">
</picture>
<center>
  <small>
    The measurement-analysis workflow showing the information loss in the noisy channel.
    <br>
    <br>
  </small>
</center>
