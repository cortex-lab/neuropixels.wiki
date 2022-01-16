# "Phase3A" vs "Phase3B (ie 1.0)" vs "2.0"

## Three versions of Neuropixels

Three versions of the Neuropixels probes in curretnly in use: "Phase3A",  "Phase3B"--also called "Neuropixels 1.0"--, and "2.0". Phase3A are the oldest, and commercially available. These were the probes described in Jun et al., Nature, 2017. Phase3B are a newer version, also called "Neuropixels 1.0", currently on sale at neuropixels.org. "2.0" is the most recent version, not commercially available yet, and were described in Steinmetz et al., Science, 2021. 

## Which version do I have? 

If you bought your probes from neuropixels.org, then they are Phase3B. Otherwise, if you received them via limited distribution from the funders of the project (i.e. from Wellcome, HHMI, Gatsby, AIBS) the easiest way to tell is to look at the probes, as they have a notably different physical appearance. 

### Phase3A:
<img src="https://github.com/cortex-lab/neuropixels/wiki/images/Phase3A.png" width="400">

### Phase3B (ie 1.0):
<img src="https://github.com/cortex-lab/neuropixels/wiki/images/Phase3B.png" width="400">

Note that Phase3B has the distinctive extra thin flex pieces on both sides of the main flex. Phase3B is also completely flat on the back side, whereas Phase3A has electronic components on one side, and the silver probe base plus epoxy on the other.
### 2.0 

## What are the differences between Phase3A, Phase3B and 2.0? 

Fundamentally they are the same device in nearly all key features, and it should be the case that any experiment that can be done with 2.0 or Phase3B can also be done with Phase3A. Here are the differences: 

* Phase3A came in four 'options' with differences in site switching, on-site amplification, and shank length (see Jun et al 2017); Phase3B and 2.0 probes all have switches for selecting sites, no on-site amplification, and 10mm long shanks. 
* All Phase3A probes have a 'staggered' site layout; Phase3B probes may have staggered or aligned; and 2.0 have sites only in the aligned configuration. 
* Sites have a 20um spacing in the Phase 3A and 3B, and 15 um in 2.0.
* Phase 3A and 3B only come in 1-shank configurations, but 2.0 may have either 1 or 4 shanks. 
* Phase 3A and 3B have 10-bit digitizers in their base, whereas 2.0 has a 14-bit digitizer. 
* Phase 3A and 3B split AP (0.3–10 kHz) and LFP (0.5–1,000 Hz) into separate signals, that are separately amplified and digitized. 2.0 does not split AP and LFP. 
* Phase3A probes have 10 internal reference sites per bank of 384 channels; Phase3B and 2.0 probes have only one but have also a large internal reference site on the tip. 
* Phase 3A and 3B types are compatible with a Kintex FPGA acquisition system (with different headstages and basestations). Phase 3B and 2.0 are compatible with the PXI acquisition system. 
* Phase3A probes have an offset from zero in the values read on the AP-band channels; in Phase3B and 2.0 probes this is minimized. 
