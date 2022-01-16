Due to the high channel count and the need to consider information from many adjacent channels in the sorting of each spike, many existing spike sorting algorithms are insufficient or unusable for data produced by Neuropixels probes.

Automatic spike sorting
-----------------------

Kilosort is an automatic spike sorting algorithm developed for Neuropixels probes that can process the data quickly and accurately. Find the code for Kilosort [here],  a paper about how Kilosort 1.0 works [here][1], and more information on Kilosort 2.5 [here][2]. Kilosort outperformed other tested algorithms in an [objective comparison].

Channel map files for using Neuropixels data with Kilosort can be found [here](https://github.com/Julie-Fabre/JF_Scripts_CortexLab/tree/master/kilosort/channelMaps), and a script to generate channel map files can be found [here](https://github.com/cortex-lab/KiloSort/blob/master/configFiles/createChannelMapFile.m). 

Manual revision of automatic results
------------------------------------

[Phy] is a gui for manually reviewing and modifying the results of the automatic algorithm. The template-gui has been developed for use with results produced by Kilosort.

See [this documentation] for a user-friendly guide to spike sorting Neuropixels data, and an [example manual curation workflow](https://github.com/Julie-Fabre/bombcell/blob/master/manualCurationPhyWorkflow.md).

## Sorting quality metrics

See [ecephys_spike_sorting](https://github.com/alleninstitute/ecephys_spike_sorting) from the Allen Institute and [sortingQuality](https://github.com/cortex-lab/sortingQuality) from the CortexLab for code to calculate some quality metrics, in python and matlab respectively. See [this paper](https://www.nature.com/articles/s41586-020-03166-8) for an example usage of quality metrics with neuropixel probes and kilosort, which uses the quality metrics found [here](https://github.com/Julie-Fabre/bombcell). 


Alternatives
------------

Other software that may work well for Neuropixels data includes [Spyking Circus] and [JRCLUST: Janelia Rocket Clust].

  [here]: http://github.com/cortex-lab/KiloSort
  [1]: http://biorxiv.org/content/early/2016/06/30/061481.full.pdf+html
  [2]: https://www.science.org/doi/10.1126/science.abf4588
  [objective comparison]: http://phy.cortexlab.net/data/sortingComparison/
  [Phy]: https://github.com/kwikteam/phy
  [this documentation]: https://phy.readthedocs.io/en/latest/sorting_user_guide/
  [Spyking Circus]: http://www.yger.net/software/spyking-circus/
  [JRCLUST: Janelia Rocket Clust]: http://www.jrclust.org/