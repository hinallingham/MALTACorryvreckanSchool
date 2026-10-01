# MALTA2 Corryvreckan School

First, while reading this README, fill in the blank parameters in the ``config`` and ``geometry`` files in ``../school/corryvreckan/training``. Some things cannot be covered in this README, so it is also a good idea to use the official Corryvreckan manual as a reference. If anything is unclear, contact hnakamura@quark.hiroshima-u.ac.jp.


## Step 1 &emsp;Creating the geometry

To analyse data with Corryvreckan, you first have to tell the software about the world it is analysing. This is done with the geometry file, which requires information such as the experimental setup you want to analyse and which detectors are used.

First, move to the working directory with
<br>
```
cd ~/school/correvreckan/training/geometry
```
<br>
In this directory you should find a file called ``template_init.conf``. Open it.
<br>
Let's start by writing the value of ``pixel_pitch`` for MALTA2, together with its unit.
<br>

A geometry file is split into one section per detector, such as ``[MALTA_0]``, and in each section the parameters are written as `key = value`. Always give the unit for values that have one (lengths, angles, ...), e.g. ``25.4mm`` or ``-0deg``. Without a unit, Corryvreckan interprets the value in its default unit (``mm`` for lengths, ``rad`` for angles), and you end up with a value you did not intend.

Including the parameters that are already filled in ``template_init.conf``, the parameters are summarised below.

| Parameter | Meaning |
| --- | --- |
| ``coordinates`` | Type of the local coordinate system in the sensor. Normally ``"cartesian"`` (Cartesian coordinates) is used. |
| ``position`` | Position (X, Y, Z) of the sensor centre in the world coordinate system. |
| ``orientation_mode`` | The order and axes in which the three angles given in ``orientation`` are applied (``"xyz"``, ``"zyx"``, ``"zxz"``). |
| ``orientation`` | Rotation of the sensor (Euler angles). |
| ``type`` | A string giving the detector type (here ``"MALTA2"``). |
| ``pixel_pitch`` | Size of one pixel (two components: column direction, row direction). |
| ``number_of_pixels`` | Number of pixels (two components: column direction, row direction). |
| ``spatial_resolution`` | Spatial resolution of the detector (column direction, row direction). Used for weighting in the track fit. |
| ``time_resolution`` | Time resolution of the detector. Needed in analyses that use relative time cuts. |
| ``role`` | The role of the detector in the setup (see below). |
| ``material_budget`` | Thickness of the sensor (+ support) as a fraction of the radiation length. Used to calculate multiple scattering of the tracks. |

Now let's go through the blank parameters in ``template_init.conf`` one by one.

**1. Z component of ``position`` (``MALTA_0``, ``MALTA_1``)**
<br>
``position`` is the world coordinate (X, Y, Z) of the sensor centre. For ``MALTA_2`` it is already filled in as ``0mm, 0mm, 25.4mm``. Think about how the three MALTA sensors are actually arranged along the beam line (their spacing, and where to put the origin), and fill in the Z coordinates of ``MALTA_0`` and ``MALTA_1``. X and Y can be the same (0mm, 0mm) for all three.

**2. ``pixel_pitch`` (``MALTA_0``, ``MALTA_1``, ``MALTA_2``)**
<br>
As explained above, this is the physical size of one pixel. Write two values with units, in the order ``column value, row value`` (e.g. ``55um, 55um``). Look up the correct value in the MALTA2 chip specification or datasheet and fill it in.

**3. ``spatial_resolution`` (``MALTA_0``, ``MALTA_1``, ``MALTA_2``)**
<br>
The spatial resolution of the detector. Like ``pixel_pitch``, it has two components. If you do not set it, Corryvreckan automatically uses ``pixel_pitch / sqrt(12)`` as the default (the standard deviation for hits distributed uniformly within a pixel). This time, after filling in ``pixel_pitch``, calculate the value yourself with this formula and write it in explicitly.

**4. ``role`` (``MALTA_0``, ``MALTA_1``)**
<br>
``role`` specifies the role of the detector in the setup. It can be one of the following:

- ``reference`` (or ``ref``): The detector used as the reference for alignment and correlation plots.
- ``dut``: Device Under Test. A detector that is not used for tracking but is the object of the analysis.
- ``auxiliary`` (or ``aux``): A detector that only provides auxiliary information such as timing, like a TLU.
- ``passive``: A detector that enters the tracking only as material (a scatterer); no data is read from it.
- ``none`` (default): None of the above; a detector used normally in the tracking.

An important rule: **the setup must contain exactly one ``reference`` detector**. ``MALTA_2`` has no ``role`` line at all; this is because an omitted line is automatically treated as ``none`` (the default). Based on the rules above, think about which ``role`` to give to ``MALTA_0`` and/or ``MALTA_1`` in this setup, and fill it in.

When all the blanks are filled, save ``template_init.conf`` and go on to Step 2.

## Step 2 &emsp;Running the prealignment

The geometry file you made in Step 1 only gives the "approximate" detector positions that we measured or estimated. In reality there are mounting errors and so on, so the X and Y offsets of the positions need to be corrected using the data itself. This is what the ``Prealignment`` module does.

The ``Prealignment`` module compares the positions of the hit clusters on the reference detector (the one with ``role = reference``) and on each of the other detectors, calculates the offset between them (the peak position of the correlation), and writes out a new geometry file in which the X and Y of each detector's position are corrected. The rotation (``orientation``) is not corrected; it is only a translation. It is used as a preliminary step before the full ``Alignment`` module (precise alignment including rotations) that comes next.

Move to the working directory with
```
cd ~/school/corryvreckan/training/config
```
<br>
and open ``template_prealign.conf``.

This file is also full of blanks, so let's fill them in one by one.

**1. ``detectors_file``**
<br>
The geometry file used as input. Give the path to the ``template_init.conf`` you filled in in Step 1 (e.g. ``"../geometry/template_init.conf"``).

**2. ``detectors_file_updated``**
<br>
Where to write the new geometry file with the positions corrected by the prealignment. Save it under a different name (e.g. ``"../geometry/template_prealign.conf"``) so that the original file is not overwritten.

**3. ``output_directory``**
<br>
The directory for analysis output such as histograms. Give a path pointing to the ``training/output`` directory, e.g. ``../output``.

**4. ``detector_names``**
<br>
The names of the detectors used in the analysis. They must match the section names in the geometry file, such as ``[MALTA_0]``, so give ``"MALTA_0", "MALTA_1", "MALTA_2"``.

**5. ``base_path``**
<br>
The path to the directory with the raw data. ``training/data`` is empty, so you need to give the path to the shared directory where the actual data is stored. Ask your instructor, or write to the e-mail address at the top of this README, where the data to use is located.

**6. ``run_number``**
<br>
The number of the run to analyse. Check which runs are available in the given ``base_path``, and write the number of the run you will analyse.

**7. ``charge_weighting``** (``Clustering4D``)
<br>
Whether clustering uses the charge-weighted centre of gravity (``true``) or the simple arithmetic mean (``false``). Think about whether MALTA2 provides any meaningful charge-equivalent information (such as ToT), and decide which is appropriate.

**8. ``method``** (``Prealignment``)
<br>
How the X and Y offsets are calculated. It can be ``"mean"`` (mean of the correlation histogram), ``"maximum"`` (the bin with the maximum of the histogram) or ``"gauss_fit"`` (mean of a Gaussian fit). We will check the result of the Gaussian fit afterwards, so set ``method = "gauss_fit"``.

### Running and checking

When the blanks are filled, run it.

```
corry -c template_prealign.conf
```

With ``method = "gauss_fit"``, the log shows lines like
<br>
```
Move in x by = ...  , and in y by = ...
Detector position after shift in x = ...  , and in y = ...
```
<br>
for each detector (except the reference). These are the X and Y offsets (shifts) obtained from the Gaussian fit to the correlation histograms, and the new position after adding them to the original position.

Next, check with the histograms that the Gaussian fit actually worked. Open ``template_prealign.root``, created in the directory given as ``output_directory``, with ROOT.

```
root -l ../output/template_prealign.root
```
<br>
```
new TBrowser
```
<br>
opens a file browser. Go to ``Prealignment`` → the folder of each detector (``MALTA_0``, ``MALTA_2``, ..., except the reference) and double-click the histograms ``correlationX`` and ``correlationY`` to display them. If the histogram has a single peak (a Gaussian distribution) and the red line (the fit function) lies nicely on top of it, the Gaussian fit has worked correctly. If the histogram is flat, has several peaks, or the fit line is off the peak, you may need to revisit the settings of ``Clustering4D`` or ``EventLoaderMALTA`` (time cuts, etc.).

Finally, once you have confirmed that the fit works, compare the ``Detector position after shift`` values shown in the log with the X and Y components of the new ``position`` of each detector in the file given as ``detectors_file_updated`` (e.g. ``template_prealign.conf``). If they agree, you have confirmed that the Prealignment module correctly wrote the result of the Gaussian fit of the correlation histograms into the geometry file. Once you have checked this, move on to the next step (the full alignment).

## Step 3 &emsp;Running the alignment (AlignmentMillepede)

The prealignment only corrected the X and Y translations, and with a simple method: "match the peak position of the correlation with the reference detector". Rotation (``orientation``) offsets and the Z direction were not taken into account. The ``AlignmentMillepede`` module instead reconstructs real tracks passing through the three detectors, and fits positions and angles simultaneously so that the track residuals are minimised.

Move to the working directory with
```
cd ~/school/corryvreckan/training/config
```
<br>
and open ``template_align.conf``. Compared with the prealignment, you will notice three new modules in the pipeline.

- ``[Correlations]``: Like in the prealignment, this module makes correlation histograms with the reference detector. All its parameters can stay at their defaults, so writing just the section header (with nothing inside) is enough to enable it. You can use it to compare the correlations before and after the alignment.
- ``[Tracking4D]``: This module connects clusters into straight trajectories (tracks). ``AlignmentMillepede`` uses the track information to adjust positions and angles, so tracking is a required preceding step.
- ``[AlignmentMillepede]``: This module iteratively fits the position and angles of each detector so that the residuals of the tracks made by the tracking (the offset between track and cluster) are minimised.

Modules are run in order from the top of the file, so also check that the order is ``EventLoaderMALTA`` → ``Clustering4D`` → ``FilterEvents`` → ``Correlations`` → ``Tracking4D`` → ``AlignmentMillepede``.

Now let's fill in the blanks.

**1. ``detectors_file``**
<br>
The input geometry file. This time, give the prealigned geometry file you made in Step 2 (e.g. ``"../geometry/template_prealign.conf"``). Note that you use the file with X and Y already corrected, not the raw ``template_init.conf``.

**2. ``detectors_file_updated``**
<br>
Where to write the final geometry file after alignment. Again, use another name (e.g. ``"../geometry/template_align.conf"``) so that nothing is overwritten.

**3. ``base_path``**
<br>
It already says ``"..//data"``, but the two consecutive slashes are probably a typo. Change it to the same path you used as base_path in the prealignment, the shared directory with the real data.

**4. ``run_number``**
<br>
You analyse the same run as in the prealignment, so write the same run number.

**5. ``charge_weighting``** (``Clustering4D``)
<br>
Decide ``true``/``false`` with the same reasoning as in the prealignment (normally it is natural to use the same setting as in Step 2).

**6. ``track_model``** (``Tracking4D``)
<br>
The model used for the track fit. You can choose a simple straight-line fit that ignores scattering, ``"straightline"``, or ``"gbl"`` (General Broken Lines), which also takes multiple scattering into account. Let's first try ``"straightline"``.

**7. ``require_detectors``** (``Tracking4D``)
<br>
Tracks are only accepted if every detector named here has a cluster on them (e.g. with ``"MALTA_0", "MALTA_2"``, only tracks with hits on both of these planes are used). Think about which of the three detectors to require (for example, requiring the two outer planes to keep the lever arm long) and give two of them.

**8. ``min_hits_on_track``** (``Tracking4D``)
<br>
The minimum number of planes with hits needed to accept a track. The default is ``6``, but this time there are only three detectors, ``MALTA_0``, ``MALTA_1`` and ``MALTA_2``, so with the default not a single track can satisfy the condition. You need a value of **3 or less**. Use ``3`` if you only want tracks with hits on all planes, or ``2`` to loosen it a little and gain statistics; decide which to prioritise.

``dofs = true, true, false, true, true, true`` in ``[AlignmentMillepede]`` says whether Translation X, Y, Z and Rotation X, Y, Z are fitted, respectively. It fits the five degrees of freedom other than the Z translation (the distance between detectors). It is not a blank, so leave it as it is.

### Running and checking

When the blanks are filled, run it.

```
corry -c template_align.conf
```

``AlignmentMillepede`` repeats the fit ``iterations = 10`` times, and the log shows the residuals and convergence information for each iteration. If the residuals get smaller as the iterations go on and finally converge (settle at a small value instead of oscillating), the alignment has worked.

When it has finished, open the file given as ``detectors_file_updated`` and compare it with the geometry file after the prealignment. Not only ``position`` but also ``orientation`` (the angles) should now have values. Also open ``template_align.root`` in ``output_directory`` with ROOT; if the correlation histograms in the ``Correlations`` folder have even sharper peaks than in the prealignment, that is evidence that the alignment is working correctly.

## Step 4 &emsp;The actual analysis (DUT performance)

The geometry alignment is now complete. Finally, let's use the aligned geometry to evaluate the performance of MALTA2 (detection efficiency, etc.). Open ``template_analysis.conf``.

Unlike the previous steps, three new modules appear: ``DUTAssociation``, ``AnalysisDUT`` and ``AnalysisEfficiency``. The official manual calls these *DUT*-type modules; they only act on detectors with ``role = "dut"`` in the geometry file.

- ``[DUTAssociation]``: Associates the tracks made by ``Tracking4D`` with clusters on the DUT by position and time (it links "this track came from this cluster").
- ``[AnalysisDUT]``: Makes the usual histograms for looking at the performance of the DUT, such as cluster size, charge and track residuals.
- ``[AnalysisEfficiency]``: Calculates the fraction of tracks on the DUT that actually have an associated cluster (the detection efficiency).

**Let's look back at Step 1 here.** The only rule set in Step 1 was "exactly one ``reference``"; nothing was said about assigning ``dut``. To run this analysis step, you will want to evaluate the performance of one of the three planes as the ``dut``. If no detector has ``role = "dut"`` yet, open the ``template_align.conf`` you made in Step 3 (the geometry file after alignment), add ``"dut"`` to the ``role`` of the detector you want to evaluate (one that is not the ``reference``), and then give that file as ``detectors_file``. Note that the analysis step does not update the geometry, so this file has no ``detectors_file_updated`` line.

Let's fill in the blanks.

**1. ``detectors_file``**
<br>
As explained above, give the geometry file after alignment to which you added ``role = "dut"`` (e.g. ``"../geometry/template_align.conf"``).

**2. ``detector_names``** (``EventLoaderMALTA``)
<br>
As before, give ``"MALTA_0", "MALTA_1", "MALTA_2"``.

**3. ``run_number``**
<br>
The number of the run you want to analyse. It can be the same run as up to the alignment, or a separate run prepared for the analysis.

**4. ``charge_weighting``** (``Clustering4D``)
<br>
Decide with the same reasoning as before.

**5. ``max_clusters_per_plane``** (``FilterEvents``)
<br>
The maximum number of clusters allowed per detector in one event. This cut removes events with far too many clusters (noisy events) from the analysis. Look at the beam intensity and the noise level of the detectors, and write a reasonable upper limit.

**6. ``track_model``** (``Tracking4D``)
<br>
As in Step 3, give ``"straightline"`` or ``"gbl"``.

**7. ``require_detectors``** (``Tracking4D``)
<br>
The same idea as in Step 3, but note that the detector set as DUT is excluded from tracking by ``exclude_dut``, so there is no point in including the DUT itself among the required detectors. Choose from the remaining, non-DUT detectors.

**8. ``exclude_dut``** (``Tracking4D``)
<br>
Whether the DUT is used to build tracks. This time we want to evaluate the efficiency of the DUT against "independent tracks built without the DUT", so set it to ``true``.

**9. ``min_hits_on_track``** (``Tracking4D``)
<br>
With ``exclude_dut = true``, one of the three planes (the DUT) is no longer used to build tracks, so only the remaining two detectors can be used for the track. The situation is different from Step 3, and the value you can give is **2 or less**. Normally it is best to use ``2``, requiring hits on both remaining planes.

**10. ``spatial_cut_abs``** (``DUTAssociation``)
<br>
In the ``um, um`` part, write (with units) the allowed position window (X, Y) for associating tracks with DUT clusters. Too small, and you lose clusters that really belong to the track; too large, and you associate unrelated clusters too. As a starting point, try a few times the ``pixel_pitch`` you set in the geometry file.

### Running and checking

```
corry -c template_analysis.conf
```

When it has finished, open ``template_analysis.root`` with ROOT and look at the efficiency histograms and graphs in the ``AnalysisEfficiency`` folder. If the efficiency is generally high inside the sensitive area of the DUT (ideally close to 100%), that is evidence that the geometry creation, prealignment and alignment were all done correctly. If the efficiency is low, revisit the cut conditions such as ``spatial_cut_abs`` and the settings of the previous steps (especially the accuracy of the geometry and the alignment).

## Step 5 &emsp;Telescope resolution with MC truth (simulated data)

In Step 4 you could look at the DUT residual (track − DUT cluster), but its width mixes two things: how precisely the DUT measures the hit, and how precisely the telescope predicts the track position at the DUT (the *telescope resolution*). With real data there is no way to separate them, because nobody knows where the particle really went. With simulated data we do know: Allpix Squared keeps the true trajectory of every particle (the MC truth). The ``AnalysisTelescope`` module compares the reconstructed tracks with this truth and gives the telescope resolution directly.

This step needs the output of the Allpix Squared school (``../../allpix-squard``), so do that school first. There, ``[CorryvreckanWriter]`` with ``output_mctruth = true`` writes two files into this directory:

- ``data/corryvreckan_Tel_3GeV_3.root``: the simulated hits **together with the MC truth** (``MCParticle`` objects).
- ``geometry/corryvreckan_Tel_3GeV_3.conf``: a geometry file with the **true** positions and orientations of the detectors, including the misalignment you put into ``3malta.conf``.

Two differences from the previous steps follow from this:

- The data is not read with ``EventLoaderMALTA`` but with ``FileReader``. The MALTA2 raw-data format (``run_XXXXXX_N.root``) has no place for the MC truth; Corryvreckan's own format does.
- No prealignment or alignment is needed: the geometry file already contains the exact positions. The detector names are the ones used in the Allpix Squared geometry (``MALTA2_0``, ``MALTA2_1``, ``MALTA2_2``), not ``MALTA_0`` etc.

Simulate enough events: only about a fifth of the simulated events actually hit the telescope, so with ``number_of_events = 10000`` you get about 2000 tracks.

Move to the working directory with
```
cd ~/school/corryvreckan/training/config
```
<br>
and open ``template_mctruth.conf``.

**1. ``detectors_file``**
<br>
The geometry file written by ``CorryvreckanWriter`` (e.g. ``"../geometry/corryvreckan_Tel_3GeV_3.conf"``). Open it once and check which detector is the ``reference`` and which is the ``dut``; they come from ``reference`` and ``dut`` in ``[CorryvreckanWriter]``.

**2. ``file_name``** (``FileReader``)
<br>
The data file written by ``CorryvreckanWriter`` (e.g. ``"../data/corryvreckan_Tel_3GeV_3.root"``).

**3. ``include``** (``FileReader``)
<br>
Which kinds of objects to read from the file. You need the event information (``"Event"``), the pixel hits (``"Pixel"``) and the MC truth (``"MCParticle"``). Without ``"MCParticle"``, ``AnalysisTelescope`` has nothing to compare the tracks with.

**4. ``charge_weighting``** (``Clustering4D``)
<br>
The same reasoning as in the previous steps: the simulation writes the hits like MALTA2 does, without useful charge information.

**5. ``track_model``** (``Tracking4D``)
<br>
Start with ``"straightline"``. Afterwards, try ``"gbl"`` as well and compare (see below).

**6. ``require_detectors``, ``min_hits_on_track``, ``exclude_dut``** (``Tracking4D``)
<br>
The same situation as in Step 4: the DUT must not be used to build the tracks, so the tracks are made from the two other planes, and both are required. Use the names ``MALTA2_n`` from the geometry file.

``momentum = 3GeV`` is already filled in. It is only used by ``"gbl"``, which needs the beam momentum to calculate the multiple scattering.

### Running and checking

```
corry -c template_mctruth.conf
```

Open ``../output/template_mctruth.root`` with ROOT (``new TBrowser``) and look at the folder ``AnalysisTelescope``:

| Histogram | Meaning |
| --- | --- |
| ``MALTA2_1/telescopeResolutionX``, ``Y`` | track − truth at the DUT: **the telescope resolution** |
| ``MALTA2_0/residualX_MC_local``, ``Y`` (and ``MALTA2_2``) | cluster − truth on a telescope plane: the intrinsic resolution of a single MALTA2 plane |
| ``MALTA2_0/residualX_MC_global``, ``Y`` (and ``MALTA2_2``) | track − truth on a telescope plane |

All of them are in mm. Things to check and think about:

- **Intrinsic resolution of one plane.** ``residualX_MC_local`` should have a width of roughly 11 µm. Compare this with the ``spatial_resolution`` = ``pixel_pitch / sqrt(12)`` you calculated in Step 1. Why are they close? (Most clusters are a single pixel, and then the only information is "the particle was somewhere inside this pixel".)
- **Telescope resolution at the DUT.** ``telescopeResolutionX`` should be narrower, about 8 µm. The DUT sits half-way between the two telescope planes, so the track position there is the average of two measurements, and the error shrinks by about ``1/sqrt(2)``. Check this with your numbers.
- **Track − truth on the telescope planes.** You will find that ``residualX_MC_global`` is identical to ``residualX_MC_local``. A straight line through two points passes exactly through both points, so the track cannot be better than the clusters it was built from. With more telescope planes the track would be better than a single plane.
- **straightline vs. gbl.** Run once more with ``track_model = "gbl"`` (e.g. ``corry -c template_mctruth.conf -o Tracking4D.track_model=gbl -o histogram_file=template_mctruth_gbl.root``). The result is the same. GBL corrects for multiple scattering by fitting a kink at each plane, but a kink can only be determined if there are measurements after it. With just two measured planes there is no information to determine any kink, so GBL ends up drawing the same straight line.
- **Back to real data.** Take the DUT residual width from Step 4 (``AnalysisDUT``). It combines the two effects as ``sigma_residual^2 = sigma_DUT^2 + sigma_telescope^2``. With the telescope resolution from this step, estimate the DUT's own resolution from the residual.

For reference, with 10000 simulated events the solution gives about 2000 tracks, a single-plane intrinsic resolution of about 11.5 µm and a telescope resolution at the DUT of about 7.8 µm, for both ``straightline`` and ``gbl``.

---

Well done! You have now gone through the whole flow: reading MALTA2 data into Corryvreckan, creating the geometry, prealignment, alignment, measuring the efficiency of the DUT, and finally determining the telescope resolution from simulation.

The modules used in these templates are only a small part of Corryvreckan. The official manual (especially the Modules chapter) describes many other modules, for masking and ROI settings, time-walk correction, online monitoring and more, so look for the ones that fit the analysis you want to do.

If the existing modules are not enough, you can also write your own module. For example, ``EventLoaderMALTA``, which we used here, was written specifically to read MALTA2 raw data into Corryvreckan. It is also very helpful to write your own debugging modules that let you look into intermediate histograms or objects on the spot; they make it much easier to find the cause when an analysis does not work. How to write modules is described in the Development/Modules chapter of the official manual, so give it a try if you are interested.

If anything is unclear, as written at the beginning, feel free to contact hnakamura@quark.hiroshima-u.ac.jp.
