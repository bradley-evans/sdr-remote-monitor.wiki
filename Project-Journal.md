## October 13th, 2017 ##

This log was opened. Initial project outline completed as deliverable [[Project Introduction]] for submission today. A [[Review of Existing Art]] page was opened to begin documenting that information.

We met with NAVSEA. The usecase for the device is to isolate and identify interference that disrupts range safety nets at installations like Camp Pendleton and MCAGCC Twentynine Palms. They get interference on these major range safety nets that can severely impact training operations, because units are not allowed to proceed with training without establishing positive communications with range safety.

The device must be able to monitor interference that occurs on and around (for an unspecified range) the target frequency. Recommend we continue to write our algorithm to be able to monitor the entire spectrum of interest, but warn that the wider the spectrum monitored, the greater the chance of false positives and other extraneous data, as well as the greater chance of missed relevant signals as the device cycles through the larger spectrum. Being able to scan a wider bandwidth will aid in determining if a signal is a harmonic of some other noise signal.

They describe our product as a proof of concept. AC power will be available at the site.

They want any LabVIEW-generated function to be runnable via a binary/executable. *What operating system? Windows?*

A spectrograph or other visualization capability is considered essential, in order to view / playback the interfering signal.

Suggestion: Take an average of the signals observed during the monitoring period, and isolate signals that deviate significantly from that average. This will need to be a running average.

Question: Filtering? How will it apply to the project? How is it implemented?