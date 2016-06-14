### Overview
This document try to address the important parameters and settings which give important impact on the jet energy resolution. 
The reconstruction is run with Background overlay turned off. Standard steering file from ILDConfig and HEAD installation of ILCsoft (HEAD-2016-05-20). 

### Calorimeter digitisation
In calorimeter digitisation processor (ILDCaloDigi) where all the calorimeter hits are digitised, the important parameters have to be set properly. 

#### Calibration coefficients
These coefficients are for absorber corrections. 
  <!--Calibration coefficients for ECAL-->
  <parameter name="CalibrECAL" type="FloatVec">CALIBRECAL1 CALIBRECAL2 </parameter>
  <!--Calibration coefficients for HCAL barrel-->
  <parameter name="CalibrHCALBarrel" type="FloatVec">CALIBRHCALBARREL</parameter>
  <!--Calibration coefficients for HCAL endcap -->
  <parameter name="CalibrHCALEndcap" type="FloatVec">CALIBRHCALENDCAP</parameter>
  <!--Calibration coefficients for HCAL plug-->
  <parameter name="CalibrHCALOther" type="FloatVec">CALIBRHCALOTHER</parameter>

<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

### MarlinPandora

### Pandora PFO analysis

### Calibration package