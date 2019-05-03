# Welcome to the ESA Summer of Code in Space 2019 - Idea List
[Department of Radiation Dosimetry of the Nuclear Physics Institute of the Czech Academy of Sciences](http://www.ujf.cas.cz/en/departments/department-of-radiation-dosimetry/index.html)
![SOCIS](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/esa_socis_logo.png)

***
## Title: Development of software for evaluation data from cosmic ray detectors AIRDOS and SPACEDOS

## Brief description of the problem

AIRDOS/SPACEDOS (Fig. 1 and Fig. 2) are open source detectors of cosmic rays used for measurement on board aircraft and spacecraft. Measured data contains information on energy deposition spectra that are used for calculation of absorbed dose in silicon which is by calibration converted to the dosimetric quantities for evaluation of radiation risk of aircraft/spacecraft crew (Fig. 3). Further, measurements on board aircraft/spacecraft enables us to study the regular and irregular fluctuations of cosmic rays caused by the space weather (Fig. 4). In contrast to on-ground continuous measurements, the advantage of in-flight measurements is that the measured data are obtained above a significant shielding layer of air.

![AIRDOS](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/AIRDOS01A_box_front.JPG)
Figure 1: AIRDOS dosimeter.

![SPACEDOS](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/spacedos.jpg)
Figure 2: SPACEDOS dosimeter. A compact variant of AIRDOS developed for space applications.

![Ambient dose rate](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/dosemap.png)
Figure 3: Ambient dose rate measured by dosimeter on board aircraft.

![Forbush decrease](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/FD.png)
Figure 4: Example of deviation in data measured on board aircraft (Liulin) in comparison with on ground data from Neutron Monitor (NM at Lomnicky Stit in Slovakia). AIRDOS and Liulin provide comparable results.

## Requirements
- Python
- Experience/knowledge of Artificial Intelligence
- Experience with data evaluation

## Task description
Goal of the work is to develop software for intelligent automated fusion of GPS and dosimetric data acquired by AIRDOS and SPACEDOS detectors during aircraft or space flights and subsequent automatic analysis of the data.

The code shall preferably be written in Python 3 language and shall include tests and documentation.

## Data retrieval and parsing
### Dosimetry data sources
AIRDOS-type are utilised for the measurements of radiation field on board aircraft. Whereas AIRDOS G also has a GPS receiver, the AIRDOS F and SPACEDOS models entirely rely on external sources for absolute date/time and position data.

Data recorded by the detector are also complemented by the following information manually written down by  the operator:
* Date and time of power on (in UTC)
* Date and time of power off (in UTC) or date and time of detector retrieval if battery is exhausted prior to power off.
* Aircraft identifier

#### AIRDOS F/SPACEDOS
These detector types do not have a GPS receiver. A text data file is provided that holds one line for each period of dosimetric measurements. Each line contains time from power on; the time drifts during the measurement.

#### AIRDOS G
Same data are provided, plus the data stream includes NMEA sentences from the GPS receiver where available.

### Position/trajectory information from ADS-B
Aircraft identifier and date of power on/off shall be used to retrieve flight data recorded by ADS-B receivers participating in the FlightAware and Flightradar24 projects for all flights of the aircraft in the power-on/retrieval period.

### Automatic data fusion and processing 
The key part of this work is the automated augmentation of the dosimetric data by date/time and position information and subsequently validation and analysis of the resulting data set.

**This will include:**
* Tagging of on-the-ground and in-flight periods in the dosimetric data.
* Matching of the in-flight periods to the flight trajectory and absolute date/time data from GPS and ADS-B databases. 
* Validation of the data and identification of cases where a manual inspection will be required (e.g. the abnormality can not be automatically identified). In some cases, the ADS-B data, GPS data or even the radiation detector data might be corrupted, invalid or unavailable. This shall be accounted for. 
* Vertical cutoff rigidity shall be computed for every record.
* Dosimetric variables shall be evaluated for valid data. These are simply computed from the detector-recorded data using provided procedures.
* For every single flight, data shall be written out with the detector-recorded data augmented by dosimetric variables, position, vertical rigidity, date/time information and a tag describing validation result of the data record.

Dosimetric data will depend on position and altitude. However, they also change in time depending on the space weather situation and possibly other factors such as environment factors (plane type, stage of flight, lightning occurrence). Features of interest will be identified in cooperation with the task mentors.

## Expected results

Scripts in a git repository that will fulfil the tasks outlined above.

This shall be demonstrated on a provided sample data set and tuned for routine operation.

Automatic identification of abnormalities/unexpected radiation events in the data recorded by the AIRDOS type detectors.

## References

[https://github.com/ODZ-UJF-AV-CR/AIRDOS01](https://github.com/ODZ-UJF-AV-CR/AIRDOS01) 

[https://github.com/ODZ-UJF-AV-CR/SPACEDOS01](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01)

Spectrometry of linear energy transfer and dosimetry measurements on board space- and aircrafts, F. Spurný, O. Ploc, I. Jadrníčková, Phys. Part. Nuclei Letters 6(1) (2009) 70-77.

Routine individual monitoring of aircraft crew exposure; Czech experience and results 1998-2008, A. Malušek, O. Ploc, I. Kovář, K. Brabcová, F. Spurný, Rad. Prot. Dos. 144(1-4) (2011) 519-522.

Measurement of dose equivalent distribution on-board commercial jet aircraft, J. Kubančák, I. Ambrožová, O. Ploc, K. Pachnerová Brabcová, V. Štěpán, Y. Uchihori, Rad. Prot. Dos. (2013).

Publicly available database of measurements with the silicon spectrometer Liulin on board aircraft, O. Ploc, I. Ambrožová, J. Kubančák, I. Kovář, T.P. Dachev, Rad. Meas. 58 (2013) 107-112.


***


For further information please do not hesitate and contact the project coordinator Ondřej Ploc (ondrej.ploc@odz.ujf.cas.cz).