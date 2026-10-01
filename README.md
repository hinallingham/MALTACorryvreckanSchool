# MALTA2 School

This repository contains two schools built around the MALTA2 telescope.

- **[corryvreckan](corryvreckan/)**: Exercises on analysing real MALTA2 test-beam data with Corryvreckan.
- **[allpix-squard](allpix-squard/)**: Exercises on producing your own simulated data with Allpix Squared, in exactly the same data format as the real data. The data you make here can be used directly in the corryvreckan exercises as well.

You can start with either one. If this is your first time, we recommend installing Corryvreckan first and trying the analysis of real data, then moving on to allpix-squard to try the simulation side.

# MALTA2 Corryvreckan School

In this directory, you will analyse MALTA2 test-beam data with Corryvreckan. Let's start by installing the analysis software, Corryvreckan.

## Step 0 &emsp;Installing Corryvreckan

### 1. Clone Corryvreckan

``cd`` to the directory on your PC where you want to install it, and clone Corryvreckan there.

```
git clone https://gitlab.cern.ch/corryvreckan/corryvreckan.git
```

### 2. Set an alias for the ``corry`` command

Set an alias so that you do not have to type the full path of the ``corry`` command every time.

```
alias corry="~/corryvreckan/bin/corry"
```
<br>
If you only type this in the terminal, the setting is lost every time you close the terminal. To keep using the ``corry`` command in future sessions, add the line above to the end of ``~/.bashrc`` (``~/.zshrc`` if you use ``zsh``), and apply it with

```
source ~/.bashrc
```
<br>

### 3. Clone the MALTA2 module

Corryvreckan supports many detectors out of the box, but it does not include the ``EventLoaderMALTA`` module, which reads MALTA2 raw data. This is a custom module written so that MALTA2 data can be imported into Corryvreckan, so clone it and add it separately.

```
cd ~/corryvreckan/src/modules
git clone https://github.com/hinallingham/CorryvreckanMALTALoadModule.git
```

### 4. Build & install

Once the module is in place, build Corryvreckan. The newly added module is compiled together with it at this point, so run this only after you have cloned the module.

```
cd ~/corryvreckan
mkdir build && cd build
cmake ..
make
make install
```
<br>
If everything up to ``make install`` finishes without errors, your environment is ready.

## Next steps

Once your environment is set up, work through the exercises following the [README](corryvreckan/training/README.md) in the ``corryvreckan/training`` directory. You will go through the whole analysis flow: writing a geometry file, prealignment, alignment, and finally measuring the efficiency of the DUT.

If anything is unclear, feel free to contact hnakamura@quark.hiroshima-u.ac.jp.

# MALTA2 Allpix Squared School

This directory explains how to simulate the MALTA2 telescope with ``allpix``. While the Corryvreckan school is about analysing real data, the goal here is to **produce your own simulated data with the same data format as the real data**. Let's start by installing the simulation software, Allpix Squared.

## Step 0 &emsp;Installing Allpix Squared

### 1. Clone Allpix Squared

``cd`` to the directory on your PC where you want to install it, and clone Allpix Squared there.

```
git clone https://gitlab.cern.ch/allpix-squared/allpix-squared.git
```

### 2. Set an alias for the ``allpix`` command

Set an alias so that you do not have to type the full path of the ``allpix`` command every time.

```
alias allpix="~/allpix-squared/bin/allpix"
```
<br>
If you only type this in the terminal, the setting is lost every time you close the terminal. To keep using the ``allpix`` command in future sessions, add the line above to the end of ``~/.bashrc`` (``~/.zshrc`` if you use ``zsh``), and apply it with

```
source ~/.bashrc
```
<br>

### 3. Clone the MALTA2 module

Allpix Squared can simulate many detectors out of the box, but it does not include the ``Malta2TreeWriter`` module, which writes the simulation output in the same data format as the real MALTA2 DAQ (MaltaMultiDAQ). This is a custom module written for this school, so clone it and add it separately.

```
cd ~/allpix-squared/src/modules
git clone git@github.com:hinallingham/Allpix2_likeMALTA2Behavior.git Malta2TreeWriter
```

### 4. Build & install

Once the module is in place, build Allpix Squared. The newly added module is compiled together with it at this point, so run this only after you have cloned the module. Geant4 and ROOT must be installed beforehand.

```
cd ~/allpix-squared
mkdir build && cd build
cmake ..
make
make install
```
<br>
If everything up to ``make install`` finishes without errors, your environment is ready.

## Next steps

Once your environment is set up, work through the exercises following the [README](allpix-squard/training/README.md) in the ``allpix-squard/training`` directory. You will go through the whole simulation chain: creating a detector model, building the geometry, setting up the beam and the physics processes, charge transport and digitisation in the sensor, and finally the output for Corryvreckan.

The simulated data you produce can be used directly in the ``corryvreckan/training`` exercises. We also recommend running prealignment and alignment on your own data instead of the real data, and checking how well they recover the misalignment you put into the geometry.

If anything is unclear, feel free to contact hnakamura@quark.hiroshima-u.ac.jp.
