# MALTA2 Allpix Squared School

First, while reading this README, fill in the blank parameters in the ``model``, ``geometry`` and ``config`` files in ``../school/allpix-squard/training``. Some things cannot be covered in this README, so it is also a good idea to use the official Allpix Squared manual as a reference. If anything is unclear, contact hnakamura@quark.hiroshima-u.ac.jp.

In the Corryvreckan school (``../corryvreckan``), you analysed real MALTA2 data taken at a beam test. In this Allpix Squared school we go the other way: the goal is to **produce your own simulated data with the same data format as the real data**. Allpix Squared is a Geant4-based software that simulates which particles hit the detector and how, how the charge is collected inside the sensor, and what pixel hits come out in the end. The simulated data you produce can also be used directly as training data for the Corryvreckan school.

## Step 1 &emsp;Creating the detector model

In the Corryvreckan geometry file, a detector was described only by numbers such as ``pixel_pitch`` and ``number_of_pixels``. In Allpix Squared you have to go one step further back and define **what the detector itself is made of and what shape it has**. This is the detector model file.

First, move to the working directory with
<br>
```
cd ~/school/allpix-squard/training/model
```
<br>
In this directory you should find a file called ``MALTA2.conf``. Open it.

Unlike the geometry file, the model file is not split into sections per detector: the whole file defines one detector type (model). Sections such as ``[implant]`` and ``[support]`` describe specific structures of the sensor (the charge-collecting region and the support board).

Including the parameters that are already filled in ``MALTA2.conf``, the parameters are summarised below.

| Parameter | Meaning |
| --- | --- |
| ``type`` | Type of sensor structure. For a monolithic detector (sensor and readout circuit on the same substrate), use ``"monolithic"``. |
| ``geometry`` | ``"pixel"`` for a pixel detector. |
| ``number_of_pixels`` | Number of pixels (two components: column direction, row direction). |
| ``pixel_size`` | Size of one pixel (two components: column direction, row direction). |
| ``sensor_thickness`` | Thickness of the sensor (the active layer that collects charge). |
| ``sensor_excess_top/bottom/left/right`` | Margin from the edge of the pixel matrix to the physical edge of the sensor. |
| ``chip_thickness`` | Thickness of the readout chip (used for non-monolithic detectors; commented out here). |
| ``[implant]`` | Shape and size of the region (implant) in each pixel that actually collects the charge. |
| ``[support]`` | Information on support material such as the PCB holding the sensor. It also affects the material crossed by the tracks (multiple scattering). |

Now let's go through the blank parameters in ``MALTA2.conf`` one by one.

**1. ``number_of_pixels``, ``pixel_size``**
<br>
In the Corryvreckan school you should already have looked up ``pixel_pitch`` and ``number_of_pixels`` in the MALTA2 chip datasheet. Write the same values, in the order ``column value row value`` (note that here they are separated by a space, not a comma), with units.

**2. ``sensor_thickness``**
<br>
The thickness of the active layer (the part that collects charge) of the MALTA2 sensor. MALTA2 is a monolithic sensor made in a CMOS process, and it uses a thin epitaxial layer. Look it up in the datasheet or specification, and write an appropriate value (in ``um``). Keep in mind the trade-off: the larger this value, the more energy (charge) each particle deposits, but the more material the sensor itself has, so multiple scattering also increases.

When all the blanks are filled, save ``MALTA2.conf`` and go on to Step 2.

## Step 2 &emsp;Creating the geometry

Now that the detector model exists, the next step is to define where in the lab, and in which orientation, the detectors are placed. The idea is almost the same as for the Corryvreckan geometry file, with one difference: on the Allpix Squared side you define the "true" positions and angles that are actually used in the simulation. The aim of this simulation is to put small offsets (misalignment) into these true positions beforehand, which you will later recover yourself with the Corryvreckan alignment.

Move to the working directory with
```
cd ~/school/allpix-squard/training/geometry
```
<br>
and open ``3malta.conf``.

You will notice three sections, ``[MALTA2_0]``, ``[MALTA2_1]`` and ``[MALTA2_2]``, in each of which only the Z component of ``position`` is blank. The X and Y components already contain small values (``0.052um``, ``145.28um``, ...). These are a tiny misalignment put in on purpose, so leave them as they are. Likewise, ``orientation`` already contains a tiny misalignment in the tilts.

The ``position`` of ``[MALTA2_2]`` is already filled in, Z component included, as ``-185.63um,124.07um,2.54cm``. As you learned in the Corryvreckan school, recall how the three MALTA sensors are actually arranged along the beam line (their spacing, and where to put the origin), and fill in the Z component of ``position`` for ``[MALTA2_0]`` and ``[MALTA2_1]``. The commented-out ``#position = 0um, 0um, ...`` lines give a hint for the "ideal" positions without misalignment.

When all the blanks are filled, save ``3malta.conf`` and go on to Step 3.

## Step 3 &emsp;Setting up the beam and the physics processes

From here on, you edit ``config/Allpix_tel_3malta.conf``. This is the main configuration file that defines the flow of the whole simulation (the module pipeline).

Move to the working directory with
```
cd ~/school/allpix-squard/training/config
```
<br>
and open ``Allpix_tel_3malta.conf``.

First, look at the ``[Allpix]`` and ``[DepositionGeant4]`` sections. ``[Allpix]`` holds the settings for the whole simulation, and ``[DepositionGeant4]`` is the module that uses Geant4 to shoot beam particles into the detectors and handle the energy deposition.

| Parameter | Meaning |
| --- | --- |
| ``model_paths`` | Path to the directory containing the detector model file you made in Step 1. |
| ``detectors_file`` | Path to the geometry file you made in Step 2. |
| ``number_of_events`` | Number of events (particles) to simulate. |
| ``multithreading``, ``workers`` | Settings for parallel processing. |
| ``output_directory``, ``root_file`` | Output directory and file name of Allpix itself. |
| ``physics_list`` | The set of physics processes (electromagnetic interactions, hadronic interactions, ...) that Geant4 takes into account. |
| ``particle_type`` | Type of the incident particle. |
| ``source_energy`` | Energy of the incident particle. |
| ``source_position`` | Position (X, Y, Z) where the beam is generated. |
| ``source_type`` | Type of spatial distribution of the beam. ``"beam"`` is a narrow beam shot from the given position in a given direction. |
| ``beam_size``, ``beam_divergence`` | Spread and divergence of the beam. |
| ``beam_direction`` | Direction in which the beam travels (a unit vector). |
| ``number_of_particles`` | Number of particles generated per event. |

Let's fill in the blanks one by one.

**1. ``model_paths``, ``detectors_file``**
<br>
Give the relative paths to the files you made in Step 1 and Step 2, respectively. Think about where ``training/model`` and ``training/geometry`` are as seen from the current file (``training/config/Allpix_tel_3malta.conf``), and write the paths.

**2. ``number_of_events``**
<br>
This time the goal is to check that everything works, so a moderate value (a few hundred to a few thousand) keeps the waiting time short while still giving the histograms you will check later some statistics.

**3. ``particle_type``, ``source_energy``**
<br>
Recall the real data used in the Corryvreckan school, and the keyword ``3GeV`` that keeps appearing in this ``school`` directory. Write the type and energy of the incident particles actually used in the MALTA2 telescope beam tests (``particle_type`` is the Geant4 particle name, e.g. ``"e-"`` for electrons).

**4. ``source_position``**
<br>
``0 0`` is already written; only the Z component is blank. The beam must start from a point well upstream of the three detectors defined in the geometry (their Z coordinates should be in the range of about ``-25.4mm`` to ``25.4mm`` after Step 2). Write an appropriate Z coordinate, including the unit (a value well upstream of the detectors, e.g. ``-400mm``).

**5. ``beam_direction``**
<br>
Give the direction of the beam as a unit vector. In Step 2 you placed the detectors along the Z axis, and with ``source_position`` you made the beam start on the negative side of the Z axis. Think about in which direction (along which of the X, Y, Z axes) the beam has to travel to hit the detectors, and write it.

When all the blanks are filled, go on to Step 4 (do not run anything yet).

## Step 4 &emsp;Charge transport in the sensor and digitisation

The energy deposited by a particle in the detector is still only "electron-hole pairs created in the silicon". From here there is a chain: the charge is carried to the electrodes (``GenericPropagation``), assigned to pixels (``SimpleTransfer``), and finally converted into hits taking the electronics noise and threshold into account (``DefaultDigitizer``). Before that, the electric field inside the sensor (``ElectricFieldReader``) and the doping profile (``DopingProfileReader``) are also needed.

| Parameter | Meaning |
| --- | --- |
| ``bias_voltage`` (``ElectricFieldReader``) | Reverse bias voltage applied to the sensor. Needed to widen the depletion region and speed up charge collection. |
| ``doping_concentration`` (``DopingProfileReader``) | Doping concentration of the substrate. The sign indicates p-type/n-type. |
| ``propagate_electrons`` (``GenericPropagation``) | Whether electrons are transported as charge carriers. With ``false``, the holes are transported instead. |
| ``threshold`` (``DefaultDigitizer``) | Only pixels whose charge (number of electrons) exceeds this value are recorded as hits. |
| ``electronics_noise`` (``DefaultDigitizer``) | Noise of the readout circuit (in number of electrons). |

Let's fill in the blanks one by one.

**1. ``bias_voltage``**
<br>
It is a reverse bias, so pay attention to the sign. Also use the fact that ``doping_concentration`` is already negative (meaning a p-type substrate), and think about the right sign and magnitude (in ``V``). Too large a value leads to excessive depletion or can break the sensor; too small a value makes charge collection slow and incomplete.

**2. ``propagate_electrons``**
<br>
MALTA2 is a monolithic sensor with an n-in-p structure (n-type implants on a p-type substrate), and the signal read out is the electrons. Think about whether this should be ``true`` or ``false``, and write it.

**3. ``threshold``, ``electronics_noise``**
<br>
These two cannot be chosen independently. If ``threshold`` is too small compared with ``electronics_noise``, pixels cross the threshold from noise alone, and you get lots of fake hits (noise hits). If it is too large, you miss even pixels that a particle really passed through. In general, the threshold is set to a few times the standard deviation of the noise. With this relation in mind, write both in units of electrons (``e``).

When all the blanks are filled, go on to Step 5.

## Step 5 &emsp;Output settings — handing over to Corryvreckan

Finally, set up how the simulation results are written out. ``[DetectorHistogrammer]`` is a module that makes check plots for Allpix itself, and it is already completely filled in. The blank ones here are ``[Malta2TreeWriter]`` and ``[CorryvreckanWriter]``.

- ``[Malta2TreeWriter]``: Writes the simulation results in **the same data format as the real MALTA2 DAQ** (``run_XXXXXX_N.root``). Thanks to this module, the simulated data can be read by Corryvreckan's ``EventLoaderMALTA`` as it is.
- ``[CorryvreckanWriter]``: Writes in Corryvreckan's own format (with event, pixel and MCParticle information). This format is read with the ``FileReader`` module, and since the MC truth (true trajectories, etc.) is saved as well, it can be used to check the simulation against the true answer.

Let's fill in the blanks one by one.

**1. ``run_number``** (``Malta2TreeWriter``)
<br>
The run number of the data you write. If you plan to put it together with the real data in the Corryvreckan training data directory (``../corryvreckan/training/data``), choose a number that does not clash with existing run numbers.

**2. ``trigger_detectors``** (``Malta2TreeWriter``)
<br>
Recall which two of the three planes are used in coincidence as the trigger (the signal that starts data taking) in the real MALTA2 telescope. Think about which detector corresponds to the DUT position in the Step 2 geometry, and which are the two ends of the telescope (the ones used for the trigger), and give the two detector names, e.g. ``"MALTA2_0", "MALTA2_2"``.

**3. ``file_name``, ``geometry_file``** (``CorryvreckanWriter``)
<br>
Where to save the output ``.root`` file and the automatically generated geometry file (``.conf``). They should go to the appropriate places in the Corryvreckan training directory (``school/corryvreckan/training``): the data into the data directory, and the geometry file into the geometry directory. Be careful with the starting point of the relative path: unlike ``model_paths`` or ``detectors_file``, these paths are **not** relative to the config file, but to the module's own output directory, ``<output_directory>/CorryvreckanWriter/`` (here ``training/output/CorryvreckanWriter/``). Count how many ``../`` you need from there to reach the ``school`` directory. It is easier to keep track if the file names are the same apart from the extension, e.g. ``corryvreckan_Tel_3GeV_3.root`` / ``corryvreckan_Tel_3GeV_3.conf``. These files are used in Step 5 of the Corryvreckan school to determine the telescope resolution from the MC truth; for that, simulate about ``10000`` events.

**4. ``reference``, ``dut``** (``CorryvreckanWriter``)
<br>
This is exactly the ``role`` concept you learned in the Corryvreckan school. Based on the arrangement of the geometry you decided in Step 2 and Step 3, specify which of the three planes is the ``reference`` (the reference detector) and which is the ``dut`` (the object of the analysis).

### Running and checking

When all the blanks are filled, run it.

```
allpix -c Allpix_tel_3malta.conf
```

When it has finished, you should have ``Allpix_Tel.root`` in the directory given as ``output_directory``; ``run_XXXXXX_0.root``, ``run_XXXXXX_1.root`` and ``run_XXXXXX_2.root`` (one per detector) named as set in ``Malta2TreeWriter``; and the ``.root`` and ``.conf`` files of ``CorryvreckanWriter`` at the paths you gave in Step 5.

First, open ``Allpix_Tel.root`` with ROOT and check it.

```
root -l ../output/Allpix_Tel.root
```
<br>
```
new TBrowser
```
<br>
opens a file browser. In ``DetectorHistogrammer``, look at the histogram ``deposited_charge`` (title ``Deposited Charge``) for each detector. If it is a distribution with a peak somewhere above 0, corresponding to the energy (charge) that a 3 GeV electron (which can be treated as a minimum ionising particle) deposits when crossing silicon of the thickness you chose in Step 1, then the charge generation and transport from ``[DepositionGeant4]`` to ``[GenericPropagation]`` are working correctly. If the histogram is empty, or the peak is at a clearly wrong value (abnormally large or small), revisit the settings of ``source_energy``, ``bias_voltage`` and ``sensor_thickness``.

Next, open ``run_XXXXXX_0.root`` with ROOT and compare its contents (tree name and branch layout) with a real-data file used in the Corryvreckan school (such as ``run_000027_0.root``). If they have the same structure, that is evidence that ``Malta2TreeWriter`` in Step 5 is working correctly.

Finally, use the data from this simulation to go through Steps 1–4 of the Corryvreckan school (``../../corryvreckan/training``) again, this time with **the simulated data you made yourself** instead of the real data. If you point ``base_path`` to the directory where ``Malta2TreeWriter`` wrote its output and set ``run_number`` to the number you gave in Step 5, you should be able to run the prealignment and alignment with the same procedure. Compare the misalignment you put into the geometry file in Step 2 with the corrections to ``position`` and ``orientation`` obtained from the alignment. If they are close, you have confirmed at simulation level that the Corryvreckan alignment works correctly.

---

Well done! You have now gone through the whole simulation of the MALTA2 telescope: defining the detector model, creating the geometry, setting up the beam and the physics processes, charge transport and digitisation in the sensor, and finally the output for Corryvreckan.

The modules used in these templates are only a small part of Allpix Squared. The official manual (especially the Modules chapter) describes many other modules, such as other charge-transport models (``TransientPropagation``, ...), digitisers that take a noise map into account (``CSADigitizer``, ...) and visualisation modules (``VisualizationGeant4``), so look for the ones that fit the simulation you want to do.

And, like ``Malta2TreeWriter``, if the existing modules are not enough you can also write your own module. How to write modules is described in the Development/Modules chapter of the official manual, so give it a try if you are interested.

If anything is unclear, as written at the beginning, feel free to contact hnakamura@quark.hiroshima-u.ac.jp.
