## October 27th, 2017 ##
This week we did a presentation on our project. We discussed the project definition, the system block diagram, a high level state machine, and project member responsibilities. Bradley will work on the collection and initialization algorithms, as well as the receiver management. Christian will work on the sorting and analyses algorithms, as well as recording capabilities. Together, Bradley and Christian will work on LabVIEW implementation and the UI. 

We received news from Alan that he will no longer be able to work on the project with us; therefore, a new timeline for the project may need to be considered. 

As far as hardware goes, Bradley received the antenna for the project earlier in the week.

## October 20th, 2017 ##
We worked on the Gantt chart for our project (see Google Drive), where we outlined a broad schedule of tasks to work on in the coming weeks in order to complete the project on time. We began subdividing tasks to individual team members. Alan will create test condition for our project to ensure quality; Bradley will have a large hand in the algorithms; and Christian will assist with LabVIEW analysis and implementation. 

We discussed some algorithms for basic signal power monitoring and what can be done for possible signal analysis. Our basic goal for this project will be to simply record all signals that exist in a preset frequency band and possess a power level above a preset threshold. This basic implementation will present its monitored events to a technician or engineer who can then sift through the data and find signals that are of interest to him/her. If we are confident we can do basic monitoring well, we will begin creating signal processing algorithms to try and ignore (or compress how we store) "expected signals" that are ever present and pose little interest. 

How we save and present the recorded data will better be understood after we get more familiar with LabVIEW. 

Bradley chose an antenna that is compatible with USRP-2920.

## October 13th, 2017 ##

This log was opened. Initial project outline completed as deliverable [[Project Introduction]] for submission today. A [[Review of Existing Art]] page was opened to begin documenting that information.

We met with NAVSEA. The usecase for the device is to isolate and identify interference that disrupts range safety nets at installations like Camp Pendleton and MCAGCC Twentynine Palms. They get interference on these major range safety nets that can severely impact training operations, because units are not allowed to proceed with training without establishing positive communications with range safety.

The device must be able to monitor interference that occurs on and around (for an unspecified range) the target frequency. Recommend we continue to write our algorithm to be able to monitor the entire spectrum of interest, but warn that the wider the spectrum monitored, the greater the chance of false positives and other extraneous data, as well as the greater chance of missed relevant signals as the device cycles through the larger spectrum. Being able to scan a wider bandwidth will aid in determining if a signal is a harmonic of some other noise signal.

They describe our product as a proof of concept. AC power will be available at the site.

They want any LabVIEW-generated function to be runnable via a binary/executable. *What operating system? Windows?*

A spectrograph or other visualization capability is considered essential, in order to view / playback the interfering signal.

Suggestion: Take an average of the signals observed during the monitoring period, and isolate signals that deviate significantly from that average. This will need to be a running average.

Question: Filtering? How will it apply to the project? How is it implemented?