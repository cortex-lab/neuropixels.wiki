Manual curation is inherently noisy and biased. Thankfully, most of manual curation can be automated with quality metrics, although we currently don't have any solutions to split or merge spikes automatically. Several toolboxes exist to compute these quality metrics:

- [bombcell](https://github.com/Julie-Fabre/bombcell) from the Carandini & Harris lab, in MATLAB. Adding an option to split and merge spikes is currently underway. See the [wiki](https://github.com/Julie-Fabre/bombcell/wiki)
- [sortingQuality](https://github.com/cortex-lab/sortingQuality) from Nick Steinmetz, in MATLAB
- [ecephys_spike_sorting](https://github.com/alleninstitute/ecephys_spike_sorting) from the Allen Institute, in Python
- [ibl brainbox metrics](https://int-brain-lab.github.io/iblenv/_autosummary/brainbox.metrics.metrics.html) (under development) from the International Brain lab, in Python