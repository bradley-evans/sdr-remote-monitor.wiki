## March 2, 2018 ##
Week 8, winter quarter. Our final presentation and demo was due. Christian worked on modifying the way saving was done so that the start frequencies of each peak signal could be saved along with timestamps and other variables that would be useful/needed for playing back the recorded signals. The implementation is messy; however, it allows playback to appear in a more informative way. The spectrum places the recorded signals into a large spectrum similar to how it is done during monitoring. Bradley added the option to pause playback. 

Cosmetic changes were made so that all front panel controls and indicators exist in tabs. Also the 'array fill' vi that would only allow for recording signals that were spaces 100 kHz from each other no requires the distance to be 150 kHz. Now that we have a peak signal bandwidth of 1 MHz, we may record the same signals multiple times. This can be changed to allow for no overlap between recordings, but the way we see it, the more peaks we record the better. We just didn't want to trigger saving for peaks that just ripple along the threshold. 

I wonder if we made a mistake in saving the power signals. Perhaps it would have been wiser to save the raw IQ data and allow the save file to compute the fft power spectrum, that way whoever is using the data could have access to the raw IQ files as they were fetched by the USRP. Regardless, it would only take a couple of minutes to change that behavior. 

## February 23, 2018 ##
Together, we fixed bugs in saving that caused wrong indices to be recorded. We also fixed a bug in reading/playback that wasn't correctly offsetting to the next batch of data. Also it was deemed that a bandwidth of +-100 kHz around a peak was not wide enough. +-500 kHz around a peak is now the norm, meaning that recorded signals are now bunches of 1 MHz. 

## February 16, 2018 ##
Bradley created a basic reading/playback VI. The playback reads the signals into a graph that appends signals onto each other.

## February 9, 2018 ##
Nothing much happened. Bradley continued on/finished a VI that could do some preliminary saving with the .tdms file format using waveform data.

## February 2, 2018 ##
Signals that peak above a threshold are now ready to be saved, meaning that they are now grouped into small arrays with a start frequency and df. The signals are grouped in bunches of 200 kHz. Christian did this using LabVIEW queues at first; however, the queue was timing out too often so he switched the data structure to arrays. The local oscillator was arranged so that its voltage should no longer 'leak' into the spectrum. It was determined that the IQ sampling rate should always be set above 1 MHz to ensure that the we can capture +-100 kHZ around a detected peak given IQ frac = 0.8. Bradley worked with these recorded signals to create a save file that was able to interpret them.

## January 26, 2018 ##
Christian and Bradley spearheaded the recording task. Christian worked on recording small samples of peaks. Bradley worked on creating a save block that will record the whole spectrum onto a .tdms file, as well as a block that interprets the recorded data. 

In order to record small, consecutive samples of peaks in regions of interest without restructuring the whole program, Christian worked on modifying the gvi that calculates the running average power spectrum to also just return the power spectrum of a sample without averaging. This was done because we want to record samples of peaks above the threshold while we do averaging in the spectrum that holds these peaks.
 
A queue of frequencies (no frequencies within 100kHz of each other) corresponding to regions of interest will be formed every time the carrier frequency list is exhausted and restarted. This queue will be used for recording the next time the monitor starts fetching data from a band containing one or more frequencies in the queue. The queue will be the data structure that is used at first, but the queue may be switched for an array if LabVIEW queuing deems tricky.

Of other note, a better solution for finding peaks above threshold was created that should identify the highest power peak in each grouping instead of just the highest out of n samples after the signal crossed the threshold. The front panel was cleaned up to now show default values in user entered fields.

## January 19, 2018 ##
Bradley worked on condensing the amount of data that is saved in the waterfall plot to save on run-time memory. The waterfall plot was the deadline for the week. 

## January 12, 2018 ##
Week 1 of the Winter quarter. Christian and Bradley discussed the format in which to record the signals that exceed the power level threshold. Some ideas included recording the whole spectrum whenever two complete spectras have peaks above the threshold at different instances. Christian added the ability to change the way the carrier array is formed, via the IQ func option. He solved issues relating to how f0 was calculated, and changed the way the start index of sub-bands is calculated. Additionally, the power level detector underwent some modifications to reduce the amount of ripples detected along with detecting better maxes above the threshold. 

## January 5, 2018 ##
Bradley encountered licensing issues with LabVIEW Communications. When it came back on he created gvis that allow for displaying a waterfall plot to the spectrum monitor. Notably, Christian pushed the aggregate spectrum and plot spectrum block out of the averaging loop to speed up run time.

## December 29, 2017 ##
Christmas week. Break time.

## December 22, 2017 ##
Christian added a basic power level threshold detector that simply returns the frequencies that have a signal above a given power level. He also worked on a revision to the spectrum monitor by rearranging USRP nodes, adding LO offsetting, and fixing other bugs. Research was done on changing the data bus to use 8 bits per sample. This would require us to set a max expected value for a given signal in order to utilize the 8 most significant bits. I'm not sure what a realistic number would be for our spectrum monitor. 

## December 15, 2017 ##
Finals week. Project break.

## December 8, 2017 ##
Week 10 of the quarter. Bradley continued to try to debug an error condition in our spectrum monitor. Christian created a test LabVIEW project to test how spectrum leakage occurs and how that will affect power level threshold detection. A baby spectrogram was created using LabVIEW's intensity graph by feeding in three noisy signals with one signal looping its frequency over the band. Professor Liang recommends for us to only use 8 bits per sample to increase our max IQ rate (this leads to an increase in baseband bandwidth per Rx fetch).

## December 1, 2017 ##
Substantial progress was made during this week. Bradley and Christian worked on a spectrum monitor from the ground up that uses LO offsetting to sweep the spectrum. It is optimized to reduce the amount of time re-tuning the local oscillator when changing the carrier frequency across the spectrum. Using the following equation.
Carrier frequency = LO frequency - DSP frequency 
DSP frequency_max for the any USRP device must be less than half the hardware bandwidth. For the USRP 2920, that would be 12.5MHz. Refer to [this reference](http://zone.ni.com/reference/en-XX/help/373380G-01/usrppropref/pniusrp_lofrequency/) from NI. 

Additionally, Bradley worked hard to convert an aforementioned wide-band spectrum monitor from LabVIEW 2016 into LabVIEW Communications 2.0.

## November 17-24, 2017 ##
Bradley and Christian continued to work on the spectrum sweeping portion of the project. Our goal for the week after Thanksgiving is to sweep the spectrum while showing the power spectrum on a live graph. Our group reviewed a wide-band spectrum monitor implementation created in LabVIEW 2016 that did this task. Christian tried to do lab experiments with the SDR but couldn't get the device to pick up any signals with the antenna. Bradley operated the USRP and his HackRF One simultaneously and compared the output frequencies to test SDR functionality. His conclusion is that both SDRs produce comparable power spectrums. 

## November 10, 2017 ##
Veteran's day was observed and there was no lab section. In the meantime our group continued to study the inner workings of the USRP 2920 device and the custom LabVIEW GVIs for interfacing with it. We became familiar with how to continuously scan the spectrum via writing to the USRP property node and updating carrier frequency.

Christian went over how the fft can cause signals to 'leak' onto neighboring frequency bins when the received and sampled signal doesn't contain an integral number of cycles, which will most definitely be the case when scanning across the spectrum. Spectral leakage creates a necessity for the use of window filters. See [this](http://www.ni.com/white-paper/4278/en/) white paper from NI.

A core VI that is used in our project calculates the power spectrum after a window filter is applied to reduce frequencies that appear in multiple fft bins. 

## November 3, 2017 ##
Bradley and Christian discussed the intricacies of RF demodulating using a sinusoidal carrier. Essentially, in order to view signals existing in the range of frequencies [f1-B,f1+B], you have to set your carrier frequency at the receiver to f1. The IQ rate (sampling frequency) needs to be at least twice the bandwidth of the signal trying to be sampled, according to the the Nyquist-Shannon sampling theorem. Thus IQ should be set to a value greater than or equal to 2B.

Our instructors, Mahdi and Kimia, instructed the class for an hour. Mahdi did a presentation describing basic LabVIEW functionality. Kimia showed how to do link budget analysis accounting for free space path loss. She also went over time difference of arrival methods using distance equations for multiple receivers that account for noise and time mismanagement. Her analysis used the Gauss–Newton algorithm.

Christian went through LabVIEW examples on file input/output using .tdms files. He created a VI that can organize multiple input waveforms into different groups and channels within a .tdms file. 

Bradley experimented with spectrum analysis. He implemented a receiver and observed the effects of using different signal processing blocks such as the power spectrum and FFT blocks.

## October 27, 2017 ##
This week we did a presentation on our project. We discussed the project definition, the system block diagram, a high level state machine, and project member responsibilities. Bradley will work on the collection and initialization algorithms, as well as the receiver management. Christian will work on the sorting and analyses algorithms, as well as recording capabilities. Together, Bradley and Christian will work on LabVIEW implementation and the UI. 

We received news from Alan that he will no longer be able to work on the project with us; therefore, a new timeline for the project may need to be considered. 

As far as hardware goes, Bradley received the antenna for the project earlier in the week.

## October 20, 2017 ##
We worked on the Gantt chart for our project (see Google Drive), where we outlined a broad schedule of tasks to work on in the coming weeks in order to complete the project on time. We began subdividing tasks to individual team members. Alan will create test condition for our project to ensure quality; Bradley will have a large hand in the algorithms; and Christian will assist with LabVIEW analysis and implementation. 

We discussed some algorithms for basic signal power monitoring and what can be done for possible signal analysis. Our basic goal for this project will be to simply record all signals that exist in a preset frequency band and possess a power level above a preset threshold. This basic implementation will present its monitored events to a technician or engineer who can then sift through the data and find signals that are of interest to him/her. If we are confident we can do basic monitoring well, we will begin creating signal processing algorithms to try and ignore (or compress how we store) "expected signals" that are ever present and pose little interest. 

How we save and present the recorded data will better be understood after we get more familiar with LabVIEW. 

Bradley chose an antenna that is compatible with USRP-2920.

## October 13, 2017 ##

This log was opened. Initial project outline completed as deliverable [[Project Introduction]] for submission today. A [[Review of Existing Art]] page was opened to begin documenting that information.

We met with NAVSEA. The usecase for the device is to isolate and identify interference that disrupts range safety nets at installations like Camp Pendleton and MCAGCC Twentynine Palms. They get interference on these major range safety nets that can severely impact training operations, because units are not allowed to proceed with training without establishing positive communications with range safety.

The device must be able to monitor interference that occurs on and around (for an unspecified range) the target frequency. Recommend we continue to write our algorithm to be able to monitor the entire spectrum of interest, but warn that the wider the spectrum monitored, the greater the chance of false positives and other extraneous data, as well as the greater chance of missed relevant signals as the device cycles through the larger spectrum. Being able to scan a wider bandwidth will aid in determining if a signal is a harmonic of some other noise signal.

They describe our product as a proof of concept. AC power will be available at the site.

They want any LabVIEW-generated function to be runnable via a binary/executable. *What operating system? Windows?*

A spectrograph or other visualization capability is considered essential, in order to view / playback the interfering signal.

Suggestion: Take an average of the signals observed during the monitoring period, and isolate signals that deviate significantly from that average. This will need to be a running average.

Question: Filtering? How will it apply to the project? How is it implemented?