# Table of contents
1. [Overview](#overview)
2. [Calorimeter digitisation](#calorimeter_digitisation)
    1. [Digitisation](#digitisation)
       * [Timing](#timing)
       * [Threshold](#threshold)
       * [Saturation](#saturation)
    1. [Absorber correction](#absorber_correction)
3. [Marlin Pandora](#marlin_pandora)
4. [Pandora PFO analysis](#pfo_analysis)
5. [Calibration package](#calibration)

<a name="overview"></a>
### Overview 
This document try to address the important parameters and settings which give important impact on the jet energy resolution. 
The reconstruction is run with *Background overlay turned off*. Standard steering file from *ILDConfig* and *HEAD installation of ILCsoft (HEAD-2016-05-20)*. 

<a name="calorimeter_digitisation"></a>
### Calorimeter digitisation 
In calorimeter digitisation processor (ILDCaloDigi), all the calorimeter hits (ECAL, HCAL) will be digitised first and then corrected for the absorber. At the end of this step, the collections of calorimeter hits will be written out and to be used as input for MarlinPandora.

This section explains the following steps:
* **Digitisation**: Mimics the electronic readout of hit energy deposition. A **_realistic option_** of digitisation can be done by turning on this option in the processor.
* **Absorber correction**: Correction according to the sampling fraction and sampling frequency.

<a name="digitisation"></a>
#### Digitisation 
As mentioned, this part mimic the electronic readout of hit energy deposition, the main effects are: record time window, threshold and saturation. 

<a name="timing"></a>
##### Timing
The record time window which is realistic for ILC detector is 100 *ns*. 
```xml
  <parameter name="UseEcalTiming" type="int">1</parameter>
  <parameter name="UseHcalTiming" type="int">1</parameter>
  <parameter name="ECALBarrelTimeWindowMax" type="float"> 100.0 </parameter>
  <parameter name="HCALBarrelTimeWindowMax" type="float"> 100.0 </parameter>
  <parameter name="ECALIEndcapTimeWindowMax" type="float"> 100.0 </parameter>
  <parameter name="HCALEndcapTimeWindowMax" type="float"> 100.0 </parameter>
```

One needs to correct for the time of propagation so these flags should be turned on properly. 
```htm
  <parameter name="ECALCorrectTimesForPropagation" type="int">1</parameter>
  <parameter name="HCALCorrectTimesForPropagation" type="int">1</parameter>
```

<a name="threshold"></a>
##### Threshold

Threshold of ECAL is not considered here so it is set with very low value:
```xml 
  <!--Threshold for ECAL Hits in GeV-->
  <parameter name="ECALThreshold" type="float">5e-05 </parameter>
```

For HCAL, a cut of half a MIP (Minimum Ionising Particle) is set:
```xml
  <parameter name="HCALThreshold" type="float">0.5 </parameter>
  <parameter name="HCALThresholdUnit" type="string">MIP</parameter>
```
The threshold can also be set in GeV. The parameter ```"HCALThresholdUnit"``` then need to be put accordingly. 

<a name="saturation"></a>
##### Saturation

```xml 
  <!-- Realistic HCal -->
  <parameter name="HCAL_apply_realistic_digi" type="int">1</parameter>
  <parameter name="HCALThresholdUnit" type="string">MIP</parameter>
  <parameter name="CalibHCALMIP" type="float">0.0004925</parameter>
  <parameter name="HCAL_maxDynamicRange_MIP" type="float">99999999</parameter>
  <parameter name="HCAL_elec_noise_mips" type="float">0.06</parameter>
  <parameter name="HCAL_deadCellRate" type="float">0</parameter>
  <parameter name="HCAL_PPD_N_Pixels" type="int">2000</parameter>
  <parameter name="HCAL_PPD_PE_per_MIP" type="float">15</parameter>
  <parameter name="HCAL_pixel_spread" type="float">0.05</parameter>
  <parameter name="HCAL_PPD_N_Pixels_uncertainty" type="float">0</parameter>
  <parameter name="HCAL_miscalibration_uncorrel" type="float">0</parameter>
  <parameter name="HCAL_miscalibration_correl" type="float">0</parameter>
```

<a name="absorber_correction"></a>
#### Absorber correction

These coefficients are used to correct for the absorber material as the energy deposit there can not be detected. 

For ECAL, the two coefficients correspond to two different absorber thicknesses. 
```xml
  <!--Calibration coefficients for ECAL-->
  <parameter name="CalibrECAL" type="FloatVec">42.9631192209 85.9262384418</parameter>
```

For HCAL, the coefficients are separated for barrel, endcap and ring (HCALOther) parts. 
```xml
  <!--Calibration coefficients for HCAL barrel, endcap, other-->
  <parameter name="CalibrHCALBarrel" type="FloatVec">49.3344654494</parameter>
  <parameter name="CalibrHCALEndcap" type="FloatVec">55.3271575116</parameter>
  <parameter name="CalibrHCALOther" type="FloatVec">31.1454028868</parameter>
```

**_Remarks:_**
These coefficients should reflect the detector material simulation. The numbers cited above are standard for baseline ILD detector design and should be a good reference to start with. 
For example, using wrong absorber material (less dense) in HCAL-Barrel will lead to a smaller ```"CalibrHCALBarrel"``` value.

<a name="marlin_pandora"></a>
### MarlinPandora

<a name="pfo_analysis"></a>
### Pandora PFO analysis

<a name="calibration"></a>
### Calibration package