---
layout: default
title: Research
---

The SCAMs@bristol research group is principally a *method-development* group, working at the interface of chemistry, physics, and applied mathematics.
Currently, our work is focused on four (interlocking) areas:

## Things Moving

We are interested in understanding how and why atoms and molecules move in a chemical system, with a particular focus on liquid dyanmics. 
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
However, turning this into a rigorous test is far from straightforward, as the comparison is affected by instrument resolution, data reduction, and the analytical model used to interpret the data.
We develop methodologies that allow simulation and experiment to be compared directly and quantitatively, with properly propagated uncertainties.
This means that neutron scattering can be used to decide whether a given force field is reproducing the true structure and dynamics of a system, and to guide the development of better ones.

## Fun Maths 

To ensure that the information we get from our experiments and simulations is of the best quality, we frequently develop new and improve existing analytical approaches.
To achieve this, we take advantage of interesting and novel topics from maths and statistics. 
This topics include Bayesian regression, model selection, and directional statistics. 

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
