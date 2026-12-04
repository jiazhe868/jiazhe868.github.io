---
title: SubMIT
permalink: /submit/
template: page.html
section: /earthquakes/
toc: true
eyebrow: Earthquake source inversion
heading: "SubMIT: subevent inversion for large earthquakes"
description: >-
  SubMIT describes a large earthquake as a few subevents and finds them by Bayesian
  sampling of global and regional seismograms. It is the method behind studies of the
  Fiji, Ridgecrest, South Sandwich Islands, Noto, and Calama earthquakes.
lead: >-
  SubMIT describes a large earthquake as a small number of subevents, each with its own
  time, location, depth, duration, and type of faulting. It fits global and regional
  seismograms with parallel Bayesian sampling, selects the number of subevents the data
  support, and reports the uncertainty of every parameter. It is the method behind my
  studies of the Fiji, Ridgecrest, South Sandwich Islands, Noto, and Calama earthquakes.
links:
  - label: Code on GitHub
    url: https://github.com/jiazhe868/SubMIT
    icon: github
  - label: Earthquake gallery
    url: /earthquakes/
    icon: arrow
---

## Why subevents

A large earthquake ruptures a fault for seconds to minutes. Along the way the rupture can change position, depth, and style of faulting. A single point source cannot reproduce the seismograms of such a rupture. A few subevents can. Each subevent is a short burst of slip with its own time, location, depth, duration, size, and moment tensor.

Subevents at different places produce a signature that stations can see. A station ahead of the rupture records the bursts close together. A station behind it records them spread out in time. A joint fit to many stations recovers where and when each burst happened.

{{ m.fig('/assets/img/submit/concept.webp', 'The idea in three panels, drawn from the result for the 2025 Mw 8.8 Kamchatka earthquake. Seven subevents describe the earthquake (left). Each releases its moment as a smooth pulse (middle). Stations in different directions see the pulses compressed or stretched in time (right).', wide=True) }}

## How it works

{{ m.table(['Part', 'What SubMIT does'], [
  ['Parameters', 'Each subevent has a centroid time, horizontal position, depth, and duration. The sampler searches these four. For every sample, damped least squares solves the five moment-tensor components exactly. The first subevent sits at the hypocenter.'],
  ['Data', 'Teleseismic P and SH waves from 40° to 90° (0.005 to 0.2 Hz) and regional three-component waveforms up to about 750 km (0.02 to 0.15 Hz).'],
  ['Green\'s functions', 'Ray theory with a CRUST1.0 source crust for teleseismic waves, and frequency-wavenumber synthetics in a 1D CRUST1.0 model for regional waves, with exact timing for each subevent.'],
  ['Prior', 'A smoothed map of the first week of aftershocks, with background seismicity removed. Hard rules keep the subevents in time order, at least 2.5 s apart, and behind a rupture front that leaves the hypocenter at the mean S velocity. A 10° Gaussian prior keeps each mechanism near the total moment tensor.'],
  ['Sampler', 'Up to 32 parallel Metropolis-Hastings chains with adaptive joint moves, relocation moves drawn from the prior, warm starts from the best model with one fewer subevent, and resampling within islands of 8 chains.'],
  ['Model selection', 'The Akaike criterion. One subevent costs about 5% of misfit. Numbers of subevents whose criterion differs by less than 2 count as tied. The smallest of them is selected, and the output names the tie.'],
  ['Uncertainty', '95% intervals for every parameter from the pooled posterior samples, with split R-hat for each parameter as a convergence check.'],
]) }}

One command runs the whole pipeline. It processes the downloaded waveforms, screens bad stations, computes Green's functions, and builds the prior. It then runs the inversions for one, two, three, and more subevents, up to seven. The last steps select the model and write the figures and a summary.

{{ m.fig('/assets/img/submit/pipeline.webp', 'From downloaded waveforms to final figures: data processing, preparation, Bayesian inversion with automatic model selection, and results.', wide=True) }}

## Four examples

The repository includes four examples with their input data. All four are version 3 runs of 17 November 2026, made from the raw downloads with 32 MPI ranks. For each example, a second search with other chain seeds selected the same number of subevents.

{{ m.table(['Earthquake', 'Subevents', 'Total Mw', 'What the model shows'], [
  ['2024 Calama, Chile, 123 km deep', '4', '7.41', 'The rupture ran 46 km down the subducting slab in 10 s.'],
  ['2024 offshore Cape Mendocino, California', '4', '7.04', 'Two subevents, 18 and 32 km from the hypocenter, hold 94% of the moment.'],
  ['2026 coastal Venezuela, a doublet', '5', '7.59', 'Three subevents, 121 to 140 km east of the hypocenter, hold 87% of the moment.'],
  ['2025 Kamchatka megathrust', '7', '8.83', 'The rupture ran about 380 km south-west along the trench in about 180 s. Seven is the limit of the search, so the number is a lower bound.'],
], num_cols=[1, 2]) }}

{{ m.fig('/assets/img/submit/results-overview.webp', 'Moment-rate functions of the four examples. Each colored area is one subevent, and the black line is their sum.', wide=True) }}

### The 2024 Calama earthquake

The Chile example is the magnitude 7.4 intermediate-depth earthquake beneath Calama, which I studied in [Nature Communications](/earthquakes/#calama2024). SubMIT selects four subevents of Mw 6.5 to 7.2 within about 15 seconds. The first sits at the hypocenter, 123 km deep. The others lie at 136, 148, and 169 km, all within 10 km of the epicenter. The rupture grew downward through the subducting slab, 46 km in 10 seconds. The published study found five subevents. Here a fifth subevent lowers the misfit by 3.5% and 3.8% in two searches, less than the 4.9% that a subevent costs.

{{ m.fig('/assets/img/submit/chile-subevents.webp', 'Four subevents of the 2024 Calama earthquake: map with mechanisms and 95% uncertainty bars, moment-rate functions, the total moment tensor, and a depth section from 123 to 169 km.', wide=True) }}

{{ m.fig('/assets/img/submit/model-selection.webp', 'Penalized misfit against the number of subevents for the four examples. Stars mark the selected models. The dashed line through each star falls 5% per subevent, the cost of one subevent.', wide=True) }}

### The 2026 Venezuela doublet

The USGS catalog lists two earthquakes near the coast of Venezuela on 24 June 2026: an Mw 7.2 event, and an M 7.5 event 30 seconds later and 147 km to the east. SubMIT fits both with one model of five subevents over about 110 seconds. The first subevent sits at the hypocenter and releases its moment in the first 7 seconds. Three subevents follow at 32 to 51 seconds, 121 to 140 km to the east. They hold 87% of the moment and lie 10 to 27 km from the second epicenter of the catalog. A fifth subevent of Mw 7.0 follows at 109 seconds. The total, Mw 7.59, equals the moment of the two catalog events together.

{{ m.fig('/assets/img/submit/venezuela-subevents.webp', 'Five subevents of the 2026 Venezuela doublet: map with mechanisms and 95% uncertainty bars, moment-rate functions, the total moment tensor, and a depth section seen from the south.', wide=True) }}

## What changed in version 3

Version 3 (November 2026) is a large revision. A group of users had reported six problems with version 2 on the 2026 Mw 7.4 Colombia earthquake. I then ran version 2 from a clean install on three earthquakes it had never seen: Panama (Mw 7.7), Tonga (Mw 7.5, 234 km deep), and Aomori (Mw 7.6). Those runs uncovered fourteen problems, and an independent code review found eleven more defects. A second user report and a review of the four examples against published knowledge of each earthquake led to further rules.

The repository's [PITFALLS.md](https://github.com/jiazhe868/SubMIT/blob/main/PITFALLS.md) documents 24 incidents with their evidence. Three of them stopped the pipeline. In eighteen, the pipeline ran to the end and drew plausible figures. Two examples:

- **Horizontal components of unequal length were left unrotated.** In the Venezuela example, 26 of 56 SH records were north or east components. The poor fits were first explained as polarity flips and then as a smooth background rupture.
- **One lucky chain could decide the number of subevents.** In the version 2 run of the Panama earthquake, 1 of 16 chains reached the selected model, and the median chain ended 17% worse. In version 3, two searches with different seeds agree within 0.4% at every number of subevents.

{{ m.table(['Part', 'Version 2', 'Version 3'], [
  ['Number of subevents', 'The smallest number within 5% of the lowest misfit. An extra subevent cost nothing.', 'The Akaike criterion. Each subevent costs about 5% of misfit, and ties are reported.'],
  ['First subevent', 'At the epicenter, with its depth searched.', 'At the hypocenter.'],
  ['Rupture speed limit', 'Measured from the centroid of the first subevent. Shallow strike-slip events were allowed 1.5 times the S speed.', 'Measured from the time the first subevent begins. The limit is the mean S velocity at the searched depths.'],
  ['Mechanisms', 'Free within 30° of the total mechanism.', 'A Gaussian prior of 10° inside the same 30° limit.'],
  ['Sampler', 'Each chain searched on its own.', 'Warm starts, relocation moves, and resampling within islands of chains. A proposal that breaks a hard rule is rejected.'],
  ['Horizontal records', 'Records of unequal length stayed unrotated.', 'Records are cut to a common time window and then rotated.'],
  ['Depth grid', 'Started at 3 km in any material.', 'Starts in rock, below the water and the soft sediments.'],
]) }}

The selections changed for two examples. California has four subevents (version 2: three), and Venezuela has five (version 2: six). Chile and Kamchatka keep four and seven.

The code is also smaller and faster. The forward model runs about twice as fast, and the pipeline shrank from 90 files and 13,800 lines to 58 files and 8,971 lines. A full run of an example on 32 cores, from raw downloads to figures, takes between 1 h 31 min and 3 h 20 min. In version 2 the inversions alone took about 3 to 14 hours.

{{ m.fig('/assets/img/submit/data-processing.webp', 'Automatic processing of real records: drift removal, alignment on the arrival, rejection of impossible amplitudes and of a sensor with reversed polarity, and weights for the three wave types.') }}

## Studies that use the method

- [2018 Fiji deep earthquake doublet](/earthquakes/#fiji2018), *Earth and Planetary Science Letters* (2020)
- [2019 Ridgecrest multi-fault models](/earthquakes/#ridgecrest2020), *Geophysical Research Letters* (2020)
- [2021 South Sandwich Islands earthquake](/earthquakes/#sandwich2021), *Geophysical Research Letters* (2022)
- [2024 Noto Peninsula earthquake and tsunami](/earthquakes/#noto2024), *Geophysical Research Letters* (2024)
- [2024 Calama earthquake](/earthquakes/#calama2024), *Nature Communications* (2025)

Two more studies use related subevent analyses. The study of [40 large deep earthquakes](/earthquakes/#deepeq2025) in *AGU Advances* (2025) used a grid-search subevent method. The study of the [2023 Turkey doublet](/earthquakes/#turkey2023) appeared in *Science* (2023).

## Install and run

SubMIT runs on Linux with SAC, an MPI library, C and Fortran compilers, Java, and conda. The sampler is written in Fortran with MPI and the forward model in C. Each example can be reproduced from its bundled run or rerun from the waveforms:

```bash
git clone https://github.com/jiazhe868/SubMIT.git && cd SubMIT
conda env create -f environment.yml && conda activate submit

./submit check                # are all dependencies installed?
./submit build                # compile the bundled Green's-function codes
./submit example california   # reproduce the 2024 California result (~10 min)
./submit compare california   # check it against the bundled numbers

./submit prepare /data/myevent   # a new earthquake: process the waveforms
./submit run /data/myevent       # then run the inversions
```

If you use SubMIT, please cite Jia et al. (2020a, 2020b, 2022a) and Jia et al. (2025a). The README lists the full references and the seismic networks to acknowledge.
