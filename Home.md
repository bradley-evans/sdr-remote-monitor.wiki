[![forthebadge](http://forthebadge.com/images/badges/made-with-crayons.svg)](http://forthebadge.com)

# Project Introduction #

This project repository describes a software defined radio-based platform for monitoring signals that occur between 30 MHz and 512 MHz. The customer for this product is the Office of Naval Research. The device is meant to be field-deployable in a shed or other semi-permanent, powered structure, where it will collect signals that may occur on the band of interest. These signals may be examined for their impact on operations, insofar as these "rogue signals" might interfere with communications or other systems.

## Project Participants ##

Christian Ardito<br>
Bradley Evans<br>
Alan Viet Nguyen<br>

Advised by:<br>
(professor name)<br>
(TA name)<br>

Prepared to fulfill the Senior Design requirement (EE-175AB) for the Bachelors of Science, Electrical Engineering degree at the University of California, Riverside.

## Initial Project Goals and Methods ##

### Project Initial Assignment Prompt ###
The starting point for this project is based upon the following prompt provided by the EE-175AB instructors.
![(image of prompt)](https://i.imgur.com/Fu6ORxo.png)

### Initial Methods ###

To support this project, we have been provided a copy of LabView and a National Instruments USRP-2920 Software Defined Radio as our initial development platform. Our intention is to develop the software that will drive the system within LabView and create a minimum viable product based on this equipment.

### Goals ###

Do an analysis on signals to determine their characteristics. Such an analysis should be able to determine whether a given signal is modulated by amplitude or frequency. 

Intelligently record signals that display periodic behaviors in order to save memory.

Create an application or environment for easy viewing of recorded events. This environment should allow event sorting by time of occurrences, durations, amplitudes, and frequencies.

### Projected Hurdles ###

A performance specification of the system requires us to be able to scan the entire 30-512 MHz spectrum continuously, at all times, while focusing on “events” within the spectrum (signals that overcome a certain amplitude threshold). Our SDR can function as a dual-band receiver, allowing us to scan through the spectrum continuously with one receiver, directing the second receiver to tune to and capture any signals of interest on the specified spectrum.

However, the bandwidth is huge and sees frequent use. It is extremely likely that multiple signals will occur simultaneously, and those cases must be considered. If I detect multiple signals of interest, which do I record? Are there conditions under which I should cease recording one signal and move to record the next? Should I suggest the exclusion of commonly-used bands, such as those allocated to amateur radio operators? How quickly can I iterate through the spectrum, and is it fast enough? Missing signals of interest is inevitable, so how many missed signals will be considered acceptable?

The rated RF frequency range for the USRP-2920 SDR is from 50 MHz - 2.2 GHz. The customer requires a device that operates from, at a minimum, 30 MHz - 500 MHz. This excludes a large and possibly crucial section of the required spectrum, indicating that our provided equipment may be inadequate. However, no NI-manufactured SDR offered for commercial off-the-shelf laboratory use appears to have an RF frequency range that dips below 50 MHz. If the 50 MHz floor is an unacceptable limitation, it may affect our ability to develop software in LabView if we are required to shift to a different technology. This is a question best answered sooner rather than later.

Usability. Nobody on our team has experience developing graphical user interfaces, and we must assume that the person operating the software is not an electrical engineer. Documentation of functionality and ease of use will be an important consideration for a military customer. 

We also need to obtain an antenna that operates on the spectrum of interest.


### Minimum Viable Product (MVP) Specifications ###

* The system receives RF signals through two software-defined radio (SDR). The SDR models are both the USRP-2920. This unit has dual Rx channels, and it can be interfaced with NI LabVIEW Communications System Design Suite.
* The user will be able to define and adjust a radio frequency band to monitor within 30 MHz and 500 MHz for Phase 1.
* The user will be able to define the power level threshold to trigger automatic signal monitoring.
* An event is a signal that meets a user’s frequency and power criteria.
* The system will record events onto a hard drive in a temporal event log.
* The system will be able to monitor and record between 1 to 14 days of events.
* The system will scan the frequency band 20 MHz at a time.
* The system will record and save an image of the event, and/or display a 5-second video recap of a recorded event.



