### Overview
This document try to address the important parameters and settings which give important impact on the jet energy resolution. 
The reconstruction is run with Background overlay turned off. Standard steering file from ILDConfig and HEAD installation of ILCsoft (HEAD-2016-05-20). 

### Calorimeter digitisation
In calorimeter digitisation processor (ILDCaloDigi) where all the calorimeter hits are digitised, the important parameters have to be set properly. 

#### Calibration coefficients
These coefficients are used to correct for the absorber material as the energy deposit there can not be detected. 

For ECAL, the two coefficients correspond to two different absorber thicknesses. 
```html
  <!--Calibration coefficients for ECAL-->
  <parameter name="CalibrECAL" type="FloatVec">42.9631192209 85.9262384418</parameter>
```

For HCAL, the coefficients are separated for barrel, endcap and ring (HCALOther) parts. 
```html
  <!--Calibration coefficients for HCAL barrel, endcap, other-->
  <parameter name="CalibrHCALBarrel" type="FloatVec">49.3344654494</parameter>
  <parameter name="CalibrHCALEndcap" type="FloatVec">55.3271575116</parameter>
  <parameter name="CalibrHCALOther" type="FloatVec">31.1454028868</parameter>
```

These coefficients should reflect the detector material simulation. The above cited numbers are more or less standard and should be a good reference to start with. 


### MarlinPandora

### Pandora PFO analysis

### Calibration package