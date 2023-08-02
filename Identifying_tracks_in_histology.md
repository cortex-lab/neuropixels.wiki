Tracks are not necessarily easy to observe in simple nissl- or DAPI-stained slices. Therefore, labeling with DiI, a fluorescent dye, is recommended. 

### Labelling 

Dip the probe in DiI, let it dry (wait about 2s), and repeat (5 - 10 times seems to work very well). If it is inconvenient to dip the whole probe, the dye can also be applied by using a micropipette, holding a drop on the end of it and running the drop over the stationary probe several times. Usually you will be able to see the probe take a pink color when the light catches it at the right angle, after the DiI has been successfully applied.

| <img src="https://github.com/cortex-lab/neuropixels/assets/29582008/0c656232-75f2-4a7a-84a5-4c1dabd8456d" width=400px> | 
|:--:| 
| *Example probe holder, allowing easy probe dipping in DiI* |

### Dyes

Normal [DiI](https://www.thermofisher.com/order/catalog/product/V22885?SID=srch-srp-V22885) or other colors (e.g. DiO, DiD) can be used for normal histology. If tissue clearing will be used, a [modified version of DiI](https://www.thermofisher.com/order/catalog/product/V22888) can be used instead. 

### Imaging 

To track probes, slices can be imaged with a confocal, 2-photon or light-sheet microscope (after tissue-clearing). 

To get highly accurate tracking results, a system with a microscope mounted on top of an automated slicer, like [this one](https://sainsburywellcomecentre.github.io/OpenSerialSection/), is very useful. 

Most fluorescence spectra are available here: [https://www.fpbase.org/](https://wiki.cortexlab.net/index.php?title=Https://www.fpbase.org/&action=edit&redlink=1).

| <img src="https://github.com/cortex-lab/neuropixels/assets/29582008/dd90a7d1-96c4-4acf-921c-dd91ba68ce15" width=400px> | 
|:--:| 
| *Example slice with a few DiI-stained probe tracks, imaged on a 2-photon at 920 nm* |

### Aligning to a reference atlas 

To align histological slices to a reference atlas, several one open source and publicly available software designed for this purpose exist:

- [SHARP-Track](https://github.com/cortex-lab/allenCCF). See [the bioRxiv paper](https://www.biorxiv.org/content/early/2018/10/19/447995) for more details.
- [AP_histology](https://github.com/petersaj/AP_histology), inspired by SHARP-Track.
- [Brain globe](https://brainglobe.info/tutorials/silicon-probe-tracking.html). See [the paper](https://www.nature.com/articles/s41598-021-04676-9) for more details.
