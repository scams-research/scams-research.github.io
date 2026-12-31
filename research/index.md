---
layout: default
title: Research
---

The SCAMs@bristol research group is principally a *method-development* group, working to improve molecular simulation and establish neutron scattering as a validation of molecular simulation; this work brings together chemistry, physics, and applied mathematics.
Currently, our work is focused on two (interlocking) areas:

## Validating Simulations

Neutron scattering is an excellent tool for studying the structure and dynamics of molecular systems, probing the same length- and time-scales as molecular dynamics simulation.
This makes it ideally suited to testing the force fields that drive simulations, whether classical potential models or machine-learned force fields.
The scattering can be calculated directly from a simulated trajectory by a Fourier transform, and we have developed methods to propagate the uncertainty in the simulation through this calculation,[^1] available in the [fourierror](https://scams-research.github.io/fourierror) package.

However, a rigorous comparison is complicated by instrument resolution, data reduction, and, in particular, the simplified analytical models conventionally used to interpret the data, which can hide the very differences we want to find.
We develop methodologies that compare simulation and experiment directly and quantitatively; for example, using simulation to inform the Bayesian analysis of quasi-elastic neutron scattering recovers information about molecular motion that is lost with traditional fitting.[^2]
The aim is for neutron scattering to become a quantitative benchmark for force fields, and a guide to developing better ones.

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

For example, we developed a physics-informed statistical model for the mean-squared displacement that gives near-optimal estimates of the diffusion coefficient, with accurate uncertainties, from a single simulation,[^3] implemented in the open-source package [kinisi](https://kinisi-dev.github.io/kinisi/).[^4]
We have since shown that this uncertainty depends on the analysis protocol, not just the simulation data.[^5]
For molecules, even computing the centre of mass in a periodic simulation cell is surprisingly subtle, and we have compared approaches, including the intrinsic mean from directional statistics, to establish how it can be done accurately.[^6]
Together, this work underpins our validation of simulations, as a comparison with experiment is only meaningful if the uncertainty on the simulated quantity is known.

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

## References

[^1]: T. Zolzaya, A. R. McCluskey, *arXiv*, 2611.12359, 2026. DOI: [10.48550/arXiv.2611.12359](https://doi.org/10.48550/arXiv.2611.12359)
[^2]: H. Richardson, K. McColl, G. Nilsen, J. Armstrong, A. R. McCluskey, *J. Phys. Chem. Lett.*, **17**(29), 8411, 2026. DOI: [10.1021/acs.jpclett.6c01399](https://doi.org/10.1021/acs.jpclett.6c01399)
[^3]: A. R. McCluskey, S. W. Coles, B. J. Morgan, *J. Chem. Theory Comput.*, **21**(1), 79, 2025. DOI: [10.1021/acs.jctc.4c01249](https://doi.org/10.1021/acs.jctc.4c01249)
[^4]: A. R. McCluskey, A. G. Squires, J. Dunn, S. W. Coles, B. J. Morgan, *J. Open Source Softw.*, **9**(94), 5984, 2024. DOI: [10.21105/joss.05984](https://doi.org/10.21105/joss.05984)
[^5]: B. J. Morgan, A. R. McCluskey, *Solid State Ionics*, **444**, 117249, 2026. DOI: [10.1016/j.ssi.2026.117249](https://doi.org/10.1016/j.ssi.2026.117249)
[^6]: H. Richardson, J. Dunn, A. R. McCluskey, *J. Chem. Phys.*, **162**(20), 204103, 2025. DOI: [10.1063/5.0260928](https://doi.org/10.1063/5.0260928)
