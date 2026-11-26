---
title: Chroma Analysis
date: 2026-11-26
tags:
  - "#signal-processing"
  - "#music-analysis"
---

Chroma refers to the different classes or 'colors' of notes that the human ears deem similar when heard, despite them being spaced by a non-linear frequency range. Any pitch is characterized by two fundamental components, namely chroma and tone height. 
C4, for example refers to a tone height of 4 (the number of octaves it is high w.r.t to the base octave) and the chroma C. Therefore the set $\{\text{C0, C1, C2, C3..}\}$
belong to the same chroma. 
## Prerequisites
Before the construction of a chromagram, we will have to define a list of thresholds. Pitch is a fairly subjective component, specific to human ears, for an objective analysis, we define (from MIDI's definition of pitch numbers),
$$
F(p)=2^\frac{{p-69}}{12}\cdot 440\,Hz
$$
Here $p$ denotes the pitch number and F corresponds to the physical center frequency. The pitch numbers of any consecutive members of a given chroma differ by 12. For pitch to be well defined, we associate all frequencies between $F(p-0.5)$ and $F(p+0.5)$ with the corresponding pitch number $p$. 
## Constructing a Chromagram
Given the spectrogram of a snippet of a musical piece (Say an audio recording of C3 being played on a piano), we perform the following sequence of operations to obtain its chromagram.
- The y-axis of the spectrogram corresponds to frequency, while that of the chromagram corresponds to pitch number. The x-axis is retained as time.
- At a given time instant (t) and for a pitch number (p), consider those frequencies defined by the threshold of a pitch number and accumulate their squared magnitudes. This sum will be the new value that represents the intensity (in terms of color) at the point (t, p) 
$$
C(t,p)= \sum_{k} |S(t,k)|^2 ,\:k:\,F(p-0.5)\leq f_k<F(p+0.5)
$$
- Also, note that the summation must obey the 12-octave folding. That is, the the contribution of all magnitudes corresponding to a given chroma family, must be accumulated together (in intervals of 12 semitones).
- Repeat the same for different time instants and pitch numbers till all the information provided by the spectrogram is exhausted.
- The obtained spectrogram may still be blurry and might not exhibit bold features, to obtain useful information, we transform the magnitudes logarithmically.
- Apply the transform to the magnitudes given by the equation, 
$$
h(x)=\ln(1+\gamma x)
$$
- By choosing a favorable $\gamma$ we force the difference between any two transformed spectral energy magnitudes to be lesser or greater than what they are actually supposed to be. 