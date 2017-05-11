How to mount a probe to a manipulator or stereotax
--------------------------------------------------

The shiny silver plate over the probe base, the “silicon spacer”, is as much in line with the axis of the probe shank as possible. Therefore it may be the optimal place to attach for straight insertions, recording geometry permitting.

![ One mounting scheme] Otherwise, you may attach to any part of the green PCB, which has a nice flat surface near the back. One such scheme is shown in the adjacent figure, and you may find stl files to 3D print these pieces [here] and [here][1]. For questions about using this system, contact Nick Steinmetz (nick.steinmetz@gmail.com).

How to break Neuropixels probes
-------------------------------

The shank of the probe is obviously the most fragile part. If the probe is dropped or sustains an impact, the shank is likely to break off at its junction with the base. This junction can be reinforced with [MasterSil 912med], though experiments are ambiguous about how much this ultimately helps.

![ Example deflections that are possible. But do not attempt!] If contact is slower, the probe can actually bend substantially before breaking; see image. So when inserting the probe, some bending should not be a concern (though presumably the force at the tip decreases substantially when the probe is bent, so pushing until very bent is unlikely to help much).

It's strongly recommended to acquire mechanical dummy probes to become accustomed to the mechanical properties before working with a real probe.

  [ One mounting scheme]: steinmetzMountingSystem.PNG "fig: One mounting scheme"
  [here]: http://data.cortexlab.net/phase3Files/p3attach_v4.stl
  [1]: http://data.cortexlab.net/phase3Files/p3_V7.stl
  [MasterSil 912med]: http://www.masterbond.com/tds/mastersil-912med
  [ Example deflections that are possible. But do not attempt!]: shankDeflection.PNG "fig: Example deflections that are possible. But do not attempt!"