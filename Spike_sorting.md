Due to the high channel count and the need to consider information from many adjacent channels in the sorting of each spike, many existing spike sorting algorithms are insufficient or unusable for data produced by Neuropixels probes.

Automatic spike sorting
-----------------------

Kilosort is an automatic spike sorting algorithm developed for Neuropixels probes that can process the data quickly and accurately. There are currently 5 (1.0, 2.0, 2.5, 3.0 and 4.0) versions of Kilosort, with the latest (4.0) not yet publicly available. There also a [Python port based on Kilosort 2.0](https://github.com/MouseLand/pykilosort), which additionally aligns all channels using an [FFT-based algorithm](https://github.com/cortex-lab/neuropixels/wiki/Recommended_preprocessing).

Find the code for all Kilosort versions [here], a paper about how Kilosort 1.0 works [here][1], more information on Kilosort 2.5 [here][2] and information about all Kilosort versions [here][3]. In 2016, Kilosort 1.0 outperformed other tested algorithms in an [objective comparison].

Channel map files for using Neuropixels data with Kilosort can be found [here](https://github.com/Julie-Fabre/JF_Scripts_CortexLab/tree/master/kilosort/channelMaps), and a script to generate channel map files can be found [here](https://github.com/cortex-lab/KiloSort/blob/master/configFiles/createChannelMapFile.m). 

Manual revision of automatic results
------------------------------------

[Phy] is a gui for manually reviewing and modifying the results of the automatic algorithm. The template-gui has been developed for use with results produced by Kilosort.

See [this documentation] for a user-friendly guide to spike sorting Neuropixels data, and an [example manual curation workflow](https://github.com/Julie-Fabre/bombcell/blob/master/manualCurationPhyWorkflow.md).

You can automate many steps of the manual curation process with [quality metrics ](https://github.com/cortex-lab/neuropixels/wiki/Quality_metrics)

Alternatives
------------

Other software that may work well for Neuropixels data includes [Spyking Circus] and [JRCLUST: Janelia Rocket Clust].

  [here]: http://github.com/cortex-lab/KiloSort
  [1]: http://biorxiv.org/content/early/2016/06/30/061481.full.pdf+html
  [2]: https://www.science.org/doi/10.1126/science.abf4588
  [3]: https://www.biorxiv.org/content/10.1101/2023.01.07.523036v1.full.pdf
  [objective comparison]: http://phy.cortexlab.net/data/sortingComparison/
  [Phy]: https://github.com/kwikteam/phy
  [this documentation]: https://phy.readthedocs.io/en/latest/sorting_user_guide/
  [Spyking Circus]: http://www.yger.net/software/spyking-circus/
  [JRCLUST: Janelia Rocket Clust]: http://www.jrclust.org/