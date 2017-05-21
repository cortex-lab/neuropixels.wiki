Basic probe details
-------------------

<img src="https://github.com/cortex-lab/neuropixels/wiki/images/probeGraphic.png" width="175">

-   Neuropixels Phase3A probes have 384 recording channels (i.e. can record 384 signals simultaneously), and up to 966 recording sites (depending on the option)
-   Recording sites are laid out in a checkerboard pattern, see geometry note below.
-   10 sites per group of 384 are reserved for selection as internal reference sites and cannot be used for recording
-   Recording sites have ~200k-ohm impedances
-   Shanks are 70µm wide and 20µm thick (for Option1, shank is 50µm wide)

How switching works
-------------------

There are 384 distinct recording channels, and each channel can potentially receive data from one of several physical recording sites on the shank. Each group of 384 sites (or 276 for Option4, see below) connects to the 384 recording channels in order. This means that site 1, site 385, and site 769 share the same recording channel, likewise for 2, 386 and 770, etc. So using the switches, you can choose to record from any one of the two or three sites that share a recording channel. In practice, while various complicated selections are possible, two configurations are convenient and sensible for most applications: 1) Any continuous block of 384 channels may be selected (e.g. 1 to 384, 100 to 483, etc); 2) A double-length, half-density array can be created by selecting odd sites in the range 1-384 and even sites in the range 385-768. This array then spans 7.68mm continuously.

Site geometry
-------------

[[images/siteGeom.png]]


The sites are arranged in a checkerboard pattern.

Each “row”, consisting of just two sites, has spacing 32µm (center-to-center). Alternate rows are offset by 16µm. Each “column”, of which there are four with 240 sites each, has spacing 40µm. So if the x-coordinates are across the face of the shank, and y-coordinates are up the length of the shank, then coordinates of the sites in order are as follows in µm:

`xcoords =   43    11    59    27    43    11    59    27    43    11    59    27 ...`

`ycoords =    0     0    20    20    40    40    60    60    80    80   100   100 ...`

For all sites, the nearest other sites are in the rows above and below, and are 22.6µm away, center-to-center.

The center of the first row of sites is 200µm away from the tip of the shank.

Site faces are 12 x 12µm. A 5µm “gutter” exists between the edge of the probe and the edge of the first sites in from the edge.

For Option1 probes, the geometry differs slightly; see figure.

<img src="https://github.com/cortex-lab/neuropixels/wiki/images/siteLayoutManual.PNG" width="300">

Probe “Options”
---------------

There are four probe “Options”. All four have the same on-probe amplification and digitization, and can all be used interchangeably with the same headstages and recording equipment.

-   Option1 probes (*no switches, no amps*) have 5mm-long shanks, and have no switches (they can only record from the most distal 384 sites) or on-site buffer amplifiers.
-   Option2 probes (*no switches, yes amps*) have 5mm-long shanks, and have no switches

