# Welcome to the ESA Summer of Code in Space 2019 - Idea List
[Department of Radiation Dosimetry of the Nuclear Physics Institute of the Czech Academy of Sciences](http://www.ujf.cas.cz/en/departments/department-of-radiation-dosimetry/index.html)
![SOCIS](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/esa_socis_logo.png)

***
## Title: Development of Software for evaluation data from Cosmic Ray Detectors AIRDOS and SPACEDOS

## Brief description of problem

AIRDOS/SPACEDOS (Fig. 1 and Fig. 2) are Open Source detectors of cosmic rays used for measurement onboard aircraft and spacecraft. Measured data contains information on energy deposition spectra that are used for calculation of absorbed dose in Silicon which is by calibration converted to the dosimetric quantities for evaluation of radiation risk of aircraft/spacecraft crew (Fig. 3). Further, measurements onboard aircraft/spacecraft enables us to study the regular and irregular fluctuations of cosmic rays caused by the space weather (Fig. 4). In contrast to on-ground continuous measurements, the advantage of in-flight measurements is that the measured data are obtained above a significant shielding layer of air.
[https://github.com/ODZ-UJF-AV-CR/SPACEDOS01](AIRDOS)

![AIRDOS](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/AIRDOS01A_box_front.JPG)
Figure 1: AIRDOS dosimeter.

![SPACEDOS](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/spacedos.jpg)
Figure 2: SPACEDOS dosimeter.

![Ambient Doserate](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/dosemap.png)
Figure 3: Ambient Doserate measured by dosimeter on board aircraft.

![Forbush Decrease](https://raw.githubusercontent.com/ODZ-UJF-AV-CR/SOCIS_2019/master/src/FD.png)
Figure 4: Example of deviation in data measured on board aircraft (Liulin) in comparison with on ground data from Neutron Monitor (NM LMKS).

## Task for a student in SOCIS program
Student task is to develop software for evaluation data from AIRDOS and SPACEDOS. The on-line database will be further used for the Space Weather alert system based on Artificial Intelligence.

### Requirements
- Python
- Experience/knowledge of Artificial Intelligence
- Experience with data evaluation

## Expected results
Scripts for obtaining dosimetric values from measured data will be developed. This scripts will be connected to a database of all measurements. 

## References

[https://github.com/ODZ-UJF-AV-CR/AIRDOS01](https://github.com/ODZ-UJF-AV-CR/AIRDOS01) 

[https://github.com/ODZ-UJF-AV-CR/SPACEDOS01](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01)

Spectrometry of linear energy transfer and dosimetry measurements on board space- and aircrafts, F. Spurný, O. Ploc, I. Jadrníčková, Phys. Part. Nuclei Letters 6(1) (2009) 70-77.

Routine individual monitoring of aircraft crew exposure; Czech experience and results 1998-2008, A. Malušek, O. Ploc, I. Kovář, K. Brabcová, F. Spurný, Rad. Prot. Dos. 144(1-4) (2011) 519-522.

Measurement of dose equivalent distribution on-board commercial jet aircraft, J. Kubančák, I. Ambrožová, O. Ploc, K. Pachnerová Brabcová, V. Štěpán, Y. Uchihori, Rad. Prot. Dos. (2013).

Publicly available database of measurements with the silicon spectrometer Liulin on board aircraft, O. Ploc, I. Ambrožová, J. Kubančák, I. Kovář, T.P. Dachev, Rad. Meas. 58 (2013) 107-112.


***


For further information please do not hesitate and contact the project coordinator Ondřej Ploc (ondrej.ploc@odz.ujf.cas.cz).