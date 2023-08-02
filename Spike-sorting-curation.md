## Manual revision of automatic results

[Phy] is a gui for manually reviewing and modifying the results of the automatic algorithm. The template-gui has been developed for use with results produced by Kilosort.

See [this documentation] for a user-friendly guide to spike sorting Neuropixels data, and an [example manual curation workflow](https://github.com/Julie-Fabre/bombcell/blob/master/manualCurationPhyWorkflow.md).

You can automate many steps of the manual curation process with [quality metrics ](https://github.com/cortex-lab/neuropixels/wiki/Quality_metrics)

## Quality metrics

Manual curation is inherently noisy and biased. Thankfully, most of manual curation can be automated with quality metrics, although we currently don't have any solutions to split or merge spikes automatically. Several toolboxes exist to compute these quality metrics:

- [bombcell](https://github.com/Julie-Fabre/bombcell) from the Carandini & Harris lab, in MATLAB. Adding an option to split and merge spikes is currently underway. See the [wiki](https://github.com/Julie-Fabre/bombcell/wiki)
- [sortingQuality](https://github.com/cortex-lab/sortingQuality) from Nick Steinmetz, in MATLAB
- [ecephys_spike_sorting](https://github.com/alleninstitute/ecephys_spike_sorting) from the Allen Institute, in Python
- [ibl brainbox metrics](https://int-brain-lab.github.io/iblenv/_autosummary/brainbox.metrics.metrics.html) (under development) from the International Brain lab, in Python

  [Phy]: https://github.com/kwikteam/phy
  [this documentation]: https://phy.readthedocs.io/en/latest/sorting_user_guide/