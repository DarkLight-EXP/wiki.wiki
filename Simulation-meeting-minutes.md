## June 15, 2026

Evan
* Copied channel masking from gemControl to GEMini, some noisy channels are gone, but also some channels appear to be more noisy. Probably because if a channel is noisy we kill it but take the average of nearby channels, and if the nearby are noisy then the channel is still noisy
* Redid pedestal calibration, more peaks show up in y direction, but less in x
* We should maybe do pedestal subtraction differently because of the noisy background
* Check long cosmic runs?

Ethan
* Pull request now need at least two approver, and codes will be more carefully reviewed

## June 08, 2026

Win
* Going through Andy’s GEM simulation code and see if there are issues in digitization
* Adding text to simulation paper and TDR

Sid
* looked at p, ip, oop after target smearing
* Compared model predicted p, ip and oop with target smeared values
* Model predicted better mass than reconstructed mass from target smeared p, ip, oop for some reason

Evan
* created event display in MatLab, trying to compare ADC for different samples and identify noise

## June 01, 2026

Logan
* Looking at TDC multiplicity and missing edges of signals

Doug
* everyone add text to paper draft!

Mike
* analysed some runs for background and with an without targets. See slides for details

Survey
* Ethan will copy over the survey code from MUSE to DL

## May 27, 2026

The meeting today was a discussion on progress made at Workfest. See slides on GitHub. TaskList for the summer is also on GitHub. 

Dean
* TDC clock and GEM time - clock look stable 

## May 11, 2026

Dean
* updating GEM position in simulation
* Will meet with Win to make sure coordinate system match up

Dulitha
* Working on channel masking and hitmap

Evan
* new coop student at triumf, will work on gem analysis and simulation

Ethan
* trying to work on a database for what runs we have
* Win: can we add gem condition. Manju: timeline available on wiki

Doug
* paper draft soon. Will need contributions from others.

Konstantin
* working on efficiency measurement but no update yet

## May 4, 2026
1. Collaboration Meeting Schedule
    1. Everyone present confirms that the schedule works for them
    2. Ethan sent emails to all speakers to confirm
2. Cannot turn on trigger scintillators
    1. Seems to be on the TRIUMF/Konstantin side of things, maybe not a cable
    2. Maybe radiation damage?
3. Kate
    1. New Co-Op student
    2. Will be added to mailing list
    3. Will work on GEM clustering
4. Mahmoud
    1. Updated his residuals to be GEM local coordinates
    2. Still see offsets
5. Sid
    1. Run a simulation in the random mode, keep everything constant
        1. See strange peaks rather than a continuous distribution
        2. Maybe issue in field? Interpolation?
        3. Which hit in Geant4? First hit in gas volume?
        4. Might be a randomly generated hit

## April 28, 2026

Xavier
* mass sensitivity to detector values, see slides for details

Mahmoud
* GEM efficiency study
* There is issue with gem and trigger alignment, need to align detectors first before looking at eff
* Plots are in global coordinates. Local GEM coordinates would be much easier to understand
* See shift in dispersive direction similar to what Dean found

Manju
* working on gem channel masking, looking at frequency of strip firing at different adc threshold
* What do we do to connective dead stripe

## April 13, 2026
Xavier
* Student meeting is now scheduled to Friday Noon

Ethan
* Slow control update
* There was a bug for earlier runs. Slowctrl info was saved to epic database but not attached to root tree as an object
* Created new plugin to fix this issue, but now must attach slowctrl file as input for detector level plugins (see slides for example command)
* Update is merged to master
* Slowctrl files are store in /data/slowcontrol
* Tutorial for grabbing slow control values is provided in slides
* GEM cosmic run update
* Very few cluster on the left, maybe apvs were not configured right
* Example of noise and dead region shown, see slides
* “Empty” strips in right top hitmaps are noisy in raw waveform (for consecutive apv chs), should be masked as dead (simulation need to match this)
* Noisy region found for dispersive coordinate ~ 20 mm

Win
* Initial look at 25MeV dipole magnet fields scan, see slides
* Focus beam image was provided but look too narrow compared to simulation
* Peak positions are off compared to simulation
* Need to check field to momentum conversion
* Ethan: we should check magnetic field stability, Win: seems stable but will make more plots
* Ethan: earlier slowctrol might have some desync issue ( in terms of time )

Erin
* GEM efficiency calculation, see slides
* Dean: Just quickly looked at two beam runs and each gem has multiplicity > 1 in roughly ~10% of events. And < 1 % of events in two cosmic runs

Dulitha
* single event view of gem adc, see slides
* Gemini and gemcontrol see overall similar features, but seems a bit less noisy and has different peak to bg ratio
* Pedestal data also has periodic peaks
* Number of entries in the histograms are different?

## April 07, 2026
Ethan
- GEM single event analysis, see slides
- Edge channels are not connected, they should be disabled
- Noise pattern does not look like they are issues of a whole apv
- APV mapping issue?
- Sample offset?
- Rectangular noise seems to always happen in right top gem, non dispersive direction
- APV was not configured correctly?
- Ziczac shape noise is common
- Sample shapes also look Ziczac. Does not seem physical.
- Clock signal issue?
- Do we see these if the beam is off?
- If 1 apv is bad, it seems then they are all bad
- Non-dispersive seems to be more noisy
- We should use cutDB for cuts. Cuts can be set in .ini but also from command line
- We should use database for runs?

## March 30, 2026
Ethan
- Update on Moller, see slides for details
- Ran simulation for right spectrometer
- Angle cuts given to generator has to be in CoM frame. 10 MeV beam energy, rest of the settings are left in default
- GEM hitmap is different orientation than data
- “Elbow” in hitmap?
- Running default setup, ie no magnet chamber etc. in the simulation

Dean
- remove in time selection in gem track
- More trigger hits than gem hits
- Detector eff update after removing in time selection. Trigger eff is near 100% while gems are below 50%
- Future update should check which trigger it is pointing to
- Cosmic, top gem cluster & trigger hit pos is correlated. Intime is correlated, out of time are not correlated
- In time should +/- 20 ns

## March 16, 2026
Dean
- Comparing GEM hits projected onto trigger with the actual recorded trigger hits
- They don’t line up in the non-dispersive direction
- LR timing may be miscalibrated
- Cosmics? Run possibly had GEM issue but will look at this for next week
- Konstantin: break down into bars for a cross check
- Michael: correlate two variables as another cross check

Erin
- Efficiency in just A and B trigger
- 37% to 44% efficiency when looking at just A side trigger
- Expect much more efficiency, should be an A trigger 

Hampton
- Working on hardware


## Software meeting 03/09/2026
Sid
- beam x reconstruction using ML, see slides for details
- Gem hit distribution overlaps largely for events from x = -1, 0, and 1 cm. It is not likely we can reconstruct beam x

Mahmoud Alstaty 
- Just joined and is interested in working on GEM analysis

Ethan
- Should we have separated meeting for analysis?
- Will work on Moller analysis

Doug
- Can try to check ADC for x and y (charge correlation) to pair x and y hits
- Mike: can look at cosmic low rate event first
- GEM hit timing? Laura: will share the study that Sofie did

## Software meeting 03/02/2026

Xavier
- effect of MSC on vertex and mass reconstruction, see slides for details
- Smearing for p, ip and oop are included in slides
- Also looked at smearing in dx and dy on GEMs
- Tried to do vertex reconstruction with just one GEM. P and ip are ok, oop are not well reconstructed
- Need to select narrow real mass range to better specify the fit resolution

Sid
- Update on beam x prediction
- Trying classification model, see slides for details
- Tried using true p, ip for prediction beam x, and tried using predicted p and ip
- Used radius to label whether or not it is a ladder hit
- Will try to use x coordinate only instead

Win
- Simulation geometry update
- No holes on the neutron shield? Roughly added holes
- Ladder in drawing is shifted upward. Shifted to y = 0 in simulation
- TOF with trigger resolution and signal attenuation
- Fine time calculation in COOKER should be fixed now
- See slides for update

Dulitha 
- moving some gem diabolist code to new plugin for gem trigger analysis

Erin
- looking at detector efficiency 
- see a lot more trigger hits than gem tracks

Dean
- Looking at GEM code

Ethan
- Will loop all runs with updated trigger code
- Collaboration meeting date is picked. Email will be sent out for hotel booking

Konstantin
- Updating standard alone trigger analysis for comparing trigger rate and beam structure
- Neighboring bars tend to fire when one bar fire

Doug
- new visiting scientist is interested in darklight analysis (now to July)
- Need help with COOKER if we want to get them involved
- Look at gem response uniformity? Efficiency? Threshold scan?

Mike
- Data backup?
- less than 100 TB amount of data
- Jan will get something at SBU?

## February 24, 2026
Win
- New pull request has updates on det eff calculation and structure placement bug fix
- Simulation for TOF between reaction vertex at target and trigger, QED events, 30 MeV, Ta target
- See slides for details
- Will look at what trigger timing look like with resolution effect next

Sid
- ML model for predicting beam x, see slides for details
- resolution is terrible if we try to predict the exactly value of beam x
- suggestion: go back to the classification model? 
- backing structure of target ladder seems to be missing in simulation
- why does the beam distribution have a structure when MSC is on?

Dulitha
- GEM group is working on repairing GEMs. Shipped GEMs were received at HU. Struggling with some DAQ issues.

## January 26, 2026
Win
- Refined eC simulation with beam width from Laura
- Combine eC and eAl simulation
- Comparing to data, beam spot looks like it should be about 1.5x to 2x larger than given 
- See slides for details

Dulitha
- cluster vs time for when the GEM stopped working
- See slides for details

## January 15, 2026
Dulitha
- checked gem strip positions, details in slides
- To do: check/update gem analysis and digitization

Sid
- new model for beam x, 1.2 beam x resolution 
- Residual is better at the acceptance edge, because there are less combination of x and ip
- Currently the outliner data points are not in training and testing, should maybe include them
- Remove chamber to get prediction for widen range?
- Leave physics effect off and test with set with physics effect

Win
- simulation geometry update, messenger class added for enable/disable parts
- radgen update
- eC elastic peak is looking similar to data now with wide beam
- Starting to look at eAl scattering more to see if we can understand bg distribution
- see slides for details

## January 08, 2026
Win
- Implementing survey result to simulation based on Doug and Jan’s calculation in the email they sent on Oct. 19th.
- North and South should probably be +/- x in lab frame instead of +/- z
- Details in slides

Sid
- Tried doing classification for beam_x reconstruction, result gives a about 2mm resolution with 90% ish confident level
- Laura: maybe try just predicting on target or off target 
- Details in slides

Manju
- GEM HV scan, detailed plots in slides
- Charge plateau but #clusters does not plateau as HV increases
- Clustering method is copied from MUSE and is using a high threshold
- Maximum HV allowed? < 4000 V?
- Mike: look at tracks? Dulitha - will have this soon, looking at efficiency


## December 11, 2025

Xavier
- working on vertex reconstruction
- Fit is not working so well after we add beam size
- Laura: we should add survey info

Sid
- if we only vary x, we can should be able to fit from gem_y
- Jan: try to ignore p, ip, oop, and only get x, at the moment we only want to see if the beam hits the target

Win
- focal plane of right arm when magnet is set to 180A is at about 2mm below the GEM
- Jan&Michael: it would be interesting to see how the peak shift vs. Y, Ethan: GEM efficiency is not uniform right now
- Background is from dark current (see Ethan’s email on the 10th)

Jan
- Communicating with Oliver for more beam time
- If we switch spool piece according the current schedule, we will likely not be able to do 15 MeV measurement
- We need to understand the background before Wednesday

## November 20, 2025

Win
- Preliminary look at the data taken last night
- Peaks in trig fine time? (MH: Should be normal)
- Will compare result with KO’s code

Mike
- not sure if magnet polarities are right

Jan
- right gems have issues with mpds

Sid
- updated tracking code and tracking vis code
- Presentation next week

Xavier
- clustering efficiency in Gemini
- Want to look at multiple tracks vs efficiency

## November 13, 2025

Ryan
- gemControl update, see slides for details
- Data decoding is done, sample dependent analysis will be done
- All codes are merged to cooker master
- Should we disable edge APVs for disk space and faster readout? We should decide after commissioning

Dulitha
- GEM latency scan, see slides for details
- Occasional diagonal noise structure in ADC (after. subtraction) per event (shown in event display, not slides), noise from cables?
- Y ADC after cm mode and pedestal subtractions shows more structure, cm mode and pedestal need to be tuned more
- Overall ADCs look fine
- Ratio of number of clusters and trigger seems to show trigger is noisy or gem is inefficient?
- Latency is twice longer than expected? 
- When cavity is on, one axis of gem show high number of cluster at low latency, need to check
- Need to check more HV
- Try source at different cover of GEMs, and we should remove plastic cover (should do this with many people together to carefully lift trigger)
- We should document runs in elog

Ethan
- boost error when compiling for specific version of boost. Removing “system” from requirement solves the issue. Pull request will be submitted.

## November 06, 2025
Win
- new code update on the trigger digit bug fix. Ethan added messenger class for target. The previous mass recon study has no target ..
- Gemtrack and trigger hit correlations seem to have some issues, Sid is looking into this

Sophie
- Adding timing and sample simulation for GEM
- Using MUSE data for pulse shape
- Will add code to COOKER
- See slides for details

Ethan
- Working on Moller scattering simulation
- Suggestions for GEM track plugin:
- GemTrack plugin plots are missing units for some of the plots
- Need to make gem track plots name more obvious
- Need to add summary canvas in gem track
- Need to change spect arm name to left and right

Laura
- Exclusion plot code is in COOKER ( python code in generator dir )
- Will submit pull request for mass recon resolution change  

Xavier
- Checking if it is necessary to use Gaus Q for finding clusters for GEM

Sid
- Debugging and updating GEMTrack plugin

Dulitha
- GemControl can read different types of data
- Manju is adding basic diagnose plots 
- Need instruction on how to take run remotely

Jan
- new firmware seems to work but been getting extra data from GEM sometimes (from both GEMs in the crate)
- CH82 is the one getting extra data, strange

Michael
- Latency scan plan
- If cosmic, add every above pedestal and see how that react to latency, all check cluster vs latency, then look at average gain vs latency and optimize 
- Source test would be better
- Mike : current event rate - 20 Hz per paddle due to condition of beamline
- Result next week?
- Jan: analysis should be done on dlserver1
- Meet again next week 


## October 09, 2025
Xavier
- Will submit pull request for new polynomial fits

Sid
- Training deep learning for mass recon study (ADC -> P, IP, OOP)

Ryan
- Ini parser has some assumption on tag ordering
- Found a work around, but potentially this is something we should fix

Weight for generator
- In simulation documentation

## September 18. 2025

1. GEM groups
    1. Ryan is working on gemControl digitization and update the data structure handling
    2. Working on analyzing some of the trigger + GEM data from May/June
        1. Some strange mapping issues, may be caused by new .ini file procedure
2. Bishoy
    1. We are not reading in weights in currently when analyzing simulation
    2. Hasn’t had a chance to fix it yet, but will work on it
3. Jan
    1. Debugging GEM readout, seems like second MPD on both crates does not receive a trigger
    2. Konstantin believes that firmware is correct
    3. Might need a splitter for working trigger signal. Konstantin suggests active splitter, but may not have one. Should check if passive splitter is ok.
4. Laura
    1. Working on GEM DAQ
    2. Helping Sophie get things set up for GEM timing analysis in simulation
5. Sid
    1. Looking at reconstructed GEM hits
    2. Sees about 1 % of events have a very poorly reconstructed angle
    3. Might have a flipped coordinate system between G4 and gemini
        1. Looked at one event that appeared flipped around 0, but should look at all events to see if this is an offset or a coordinate system flip
6. Xavier
    1. Looking at polynomial vertex reconstruction
        1. Evaluation R^2 and MSE for polynomial fitting
        2. Also using Lasso for cost function to evaluate polynomial coefficient strength on fit
        3. Some of the fits may be stuck in a local minimum as the R^2 gets worse with higher order polynomial
        4. 


## September 4, 2025
Xavier
- Working on polynomial fit study: trying to find which terms in the equation contribute more, and if some of the terms should be removed.
- Possibly presentation next week.
- Trying to understand detector acceptance for electron ( acceptance for P might be wider than we thought )

Bishoy
- will check the weight in COOKER

Ryan
- GemControl: made raw plots for test lab
- Waiting for new data

Laura
- new student! Welcome, Sophie!

Win
- Trigger analysis update
- Code is only on my GitHub because it does not work for simulation
- Basic functionality of unpacking data are there now
- Need to test with data
- See slides for details

## August 19, 2025
Win
- working on trigger code
- Cooker weight is broken

Andy
- timing can be used to improve tracking if timing resolution < 30 ns
- Works better for track angle > 30 deg
- See slides for details

Dulitha
- Started to work on GEM control 
- Trying to fix GEMs that are sent back

## August 12, 2025
Win
- eC scattering simulation with radgen, see slides
- Some ideas for calibrated detector position and spectrometer based on simulation
- Ethan: background and noise might be high in beam, we will need to check data to finalized our plan
- Survey information exists, should add to simulation

Sid
- mass recon resolution study update, see slides
- GEM x resolution affect p, while y affect ip angle more.
- Resolution of x is crucial for mass resolution

Ethan
- added two generators: 
  - MollerBhabha: need to boost events
  - eC BH: code asks for scattering angle. Need to check how to the events are generated. Flat angel distribution with weight? 
- Win: need trigger file. During the meeting we tried to take a run. DL fridge froze for a while, but eventually we were able to take data (run1432.root). EPIC variables might not be working right.
- Data is in /data/darklight/

## August 05, 2025
Win
- Cooker should be all working?
- 10 MeV eC scattering. Able to run simulation with generated events now
- Quickly tested moving GEM position off the focal plane: elastic peak position changed, and got wider
- Will present in more details

Sid
- mass recon after recent GEM analysis update

Bishoy
- Currently cannot change root file name in single thread
- Reinstalled geant4 without multithreading

Dulitha
- Any recent GEM data to look at? Old data segfault when running gem control because of data format change
- Ethan: the ones taken at the testing lab should be ok? 

Ethan
- If you need an account for the DL computers, please send email and it will be setup for you.

## July 29, 2025
Xavier
- Mass resolution vs gem plane angle ( see slides for details
- Fit polynomial at default position, then change plane angle
- Will try re-fit after changing angles

Andy
- GEM clustering update ( see slides for details
- Fixed bug in gain table
- Dynamic threshold for identifying cluster
- Optimized convolution layer width
- All updates are in current pull request

Sid
- will create pull request for the xgb model for time of flight

## July 22, 2025
Win, Bishoy
- Updated GEMini digitization to match data format with real data
- COOKER should be all fixed now with the newest pull request
- GEMini run starts up twice (Bishoy will check this
- Need to set root file name in .mac when running simulation ( default option is not working?
- Chatted with Jan about RadGen, will look at that next

Andy
- Updated GEM tracking and clustering algorithm, see slides for details
- 30 ns/mm average drift speed
- 5-10 ns timing resolution 
- Try if timing can help with clustering

Duluth, Ryan, Manju
- Issue with current branch, cannot compile
- gemcontrol?

## July 15, 2025
Sid
- Working on XGB model for time of flight

Andy
- Working on GEM clustering and tracking

Xavier
- Working on GEM angle impact on mass resolution

Kate, Jan
- If we have cosmic data now, can we do reconstruction?
- Andy is working on cluster reconstruction and tracking
- Trigger daq needs work
- Multi-sampling mode analysis? ADC values now is only roughly constructed, better reconstruction will come soon

Win
- Will work on Radgen with Jan next week to look at 10 MeV eC scattering 

## July 08, 2025
Sid, Xavier
- Looking at timing reconstruction 
- Will continue mass res study with angle change
- Random gun momentum range does not seem to match acceptance

Jan
- Deleted xml files
- Move g4DL out of plugin 
- GemControl needs to add ini

Bishoy
- Cleaning up g4DL

Andy
- New GEM digitization based on HEED and Garfield simulation is implemented, see slides for more details. Written documentation will be added soon too.
- Cosmic data to verify hit distribution? NIM cables need to be installed; Trigger FPGA code will be sorted out; then we can take cosmic data.

## June 24, 2025
Win
- Andy updated gem digtization based on HEED and Garfield simulation. Look up table is used to determine number of secondary electrons and ADC gain. Will present in details next week.
- Updated mcVertex to include time and path length information. Will submit pull request.

Sid
- Tracking event display is all good. Pull request is merged.
- Working on xgb to work with new mcVertex.

Xavier
- Mass resolution vs GEM position with respect to the focal plane. See slides for details.


## June 24, 2025
Bishoy
- will get rid of multithread

Sid
- event display for tracks on gem and trig 
- 3 taps created for combined view, left view and right view
- Combined view is working, left and right need some debugging

Xavier
- looking at the mass recon study
- Trigger summary plots, pull request merged 

Andy
- Looking at GEM digitization

Ethan, Jan, Laura,
- Working on installation
- 3 gems are installed, working the 4th
- Fixing survey result 
- HDMI cable is good
- Need to redo LV cables.
- Will do trigger SC cables soon.

## June 17, 2025
Ethan, Laura
- things are installing 
- Beamline is mostly ready
- Vacuum chamber is pumping down, no leaking
- HDMI cables are not working, needs to order more, will arrive today
- Survey information coming soon, simulation will need to be updated
- Need to find if GEM is on focal plane
- How GEM position vs focal plane will affect the mass recon? (Will continue this study

Andy
- Garfield simulation for GEM, distribution per events simulated. see slides for details
- Will work on digitization next
- Cluster shape can also give information of track?

Sid
- Working on 3D eventdisplay for GEM track

Bishoy
- Pull request merged, new init parser is in master code now
- we are aware now the simulation will give pointer error at the end, will be fixed soon.
- Compiling issue that Michael has: need to upgrade os or clang?
- We should change std c++ to c++20?
- Get rid of multi-thread?

Jan
- sign up software for shifts available, will need to set up for shift plan

Kate
- Working with Andy on the GEM simulation

Discussion of GEM digit
- Will find probability function of numbers of electrons and gain to turn simulated hits to cluster
- Will use middle of gas volume for “true hits”
- Use Sr to get some tracks for study?
- Will also use the first and last hit in in GEM in simulation
- Will see how curved the tracks are in simulation

## June 10, 2025
Xavier
- pull request for vertex recon and mass recon, see uploaded slides for details

Sid
- GEM track is updated to work with new GEMini output
- Updated to work with geometry library update
- Seems to have issue finding correct tracks however

Andy
- Making progress on Garfield simulation
- Will show result next week

Win
- trying to update spectrometer and mass recon calibration. True vertex info is written out to sim root tree, but is there a plugin/recipe to output the true vertex info? 
- Plan for the next couple of weeks: shift worker plots (suggestions? Xavier?), event display (Sid will start on this)

Bishoy
- visco should work with the testing branch

## June 05, 2025
Xavier
- Will submit pull request for the mass recon
- Trying to solve merge conflict

Bishoy
- updated more on the submodule issue, but this seems to be a Win only issue

Ethan
- code cleanup, pull request submitted
- Hoping to do gem test install today
- Part of the beam line will be put back today
- Dipole will be installed

Win
- (simulation) Smaller steps in GEM produced no hits, something seems wrong
- Will check theoretical energy deposit in GEM

## May 22, 2025
Win
- GEM digitization hits seems to have issue which cause "multiple tracks" per event.
- Bishoy is working on figuring out the submodule issue
- Will send out new pole about time

Ethan
- All GEMs arrived
- Readout is fixed, pull from Ethan’s cooker repo for update
- Looking at cosmic event
- Need updated firmware for continuing updating DAQ
- Efficiency is weirdly low currently, ~20% (6 sample mode) ~30% (single sample), maybe config issue with APV
- Analysis issue? Threshold setting?

## May 15, 2025
Ethan
- New runs with new MPD readout cannot be converted with midasconverter. Trying to fix this.
- Latest DAQ code is in https://github.com/DarkLight-EXP/DL_DAQ

Sid
- Changed xgboost code from git submodule to subdirectory. Pull request sent. 

Win
- Issue of submodules with pulling eetsumCooker branch still exists. Will chat with Bishoy. 
 
> `warning: b42a2d4fe297bdba2bfa8ff14b06f3a5cb14bd93:.gitmodules, multiple configurations found for 'submodule.src/plugins/resolution.path'. Skipping second one!
> warning: b42a2d4fe297bdba2bfa8ff14b06f3a5cb14bd93:.gitmodules, multiple configurations found for 'submodule.src/plugins/resolution.url'. Skipping second one!
> warning: b42a2d4fe297bdba2bfa8ff14b06f3a5cb14bd93:.gitmodules, multiple configurations found for 'submodule.src/plugins/MC/resolution.path'. Skipping second one!
> warning: b42a2d4fe297bdba2bfa8ff14b06f3a5cb14bd93:.gitmodules, multiple configurations found for 'submodule.src/plugins/MC/resolution.url'. Skipping second one!
> warning: b42a2d4fe297bdba2bfa8ff14b06f3a5cb14bd93:.gitmodules, multiple configurations found for 'submodule.src/Generators/MainzGen.path'. Skipping second one!
> warning: b42a2d4fe297bdba2bfa8ff14b06f3a5cb14bd93:.gitmodules, multiple configurations found for 'submodule.src/Generators/MainzGen.url'. Skipping second one!`

Ryan
- Michael shipped supplies for GEMs.

## May 08, 2025
Win
- New pull request from Sid is merged. xgboost is added to COOKER. But the training Python code is a git submodule, which can be hassle. Will ask Sid to convert to a normal subdirectory with git history.

Jan
- Shift sign-up software is almost ready
- DL cooker is abled to be installed on RedHat9 with ROOT 6.32, Geant 4.11.3 with independent CLHEP, and xgboost from source.  

## May 01, 2025
Win
- most updated version of Xcode, geant4, root should work with cooker

Xavier
- separated mass recon and vertex recon

Ethan
- pull request is merged
- Added find xgboost in cmakelist
- Will check code compatibility with recent version of cmake and boost (done for muse but will do the same for darklight)
- FLUKA, sent numbers to Stephanie

Sid
- Flying to TRIUMF

Daniel
- Trigger frame study update
- Frame does not affect active region
- Small effect on nonactive region, but more statistic is needed to confirm the efficiency change
- Will check GEM next
- Will add more trigger option in Geant4

Bishoy
- New parser and XML are both available, change to what you want in build option. Default is xml’
- New config take advantage of multi-map to pair stuff
- Code works on Cedar
- Function order in startup tag etc. are not preserved, will update
- “Empty space” is fine (ie A = B is the same as A=B)
- Load init with @include. If error is made, message will be printed to tell you which line is wrong
- See slides for examples
- Init for loading parameters are very similar to before. Parameters for the most recent run will be kept. It is ok to not have the “id”, just - leave it empty. Example in gemini.xml.

## April 17, 2025
Bishoy
- Will merge branch this Friday
- Will present next Wednesday

Xavier
- Working on mass recon and vertex recon with polynomial, helping sid debug gemTrack
- Will create mass recon plugin (the calculation code in currently in his vertex recon code)

Sid
- Rewriting gem track plugin
- Vertex recon with xgboost, everyone will need to install xgboost
- Creating vertex tree

Daniel
- Working on trigger frame study (need result for Gabby soon)

Ethan
- Magnetic field, no new mapping yet, Shaquille is on vacation until next Thursday
- Investigating shift schedule software, probably need to write something custom (Jan will do this). 
- Using excel sheet to collect people’s availability

Laura
- GEM updates coming soon

## April 10, 2025
- Xavier tested new branch, the old stuff is still working
- SBU DL workfest tomorrow

## April 03, 2025
Win
- testing latest root with c++20 on Mac
- Please send root/geant4/cooker compilation notes if you have any
- Xavier is able to create vertex plugin to read gem track output tree and reconstruct mass 

Sid
- How to load trained xgboost model? 
- Use tools to convert model then we don't need to link python lib 
- Talk to Laura (Onnx) and Kyle and Jan (function in TMVA in latest ROOT) about available methods

Ethan & Laura
- both GEMs are reading out 
- Next week will talk about absolution field scale. New field is measured with new power supply, difference between measured and calculated is larger now (7% difference in total)… we could scale this away in data but why is probably there?
- Did they turn current to higher than bring it down to target current? Current measured field is too high compared to calculated.
- All calculations agree within a percent
- Can use scattering elastic peak to define field and current
- Coil has more turns than we think? (We expect 60 turns.. not likely this is wrong, but it is hard to check. Cannot see coil but can measure resistance.)
- Going to measure another dipole and see if difference is consistent
- Use another probe?
- Power supply is not the one we have

Bishoy
- Everyone please test new branch. Will merge code next week.


## March 27, 2025
Bishoy
- Will merge the branch with new parser soon, it will default to use the old xml, but can be set to use new custom parser with -DUSE_XML=OFF when compiling code
- For new parser, space before and after “,” is fine, around “=“ is not ok (will check if code allow more flexibilities)
- Code has been tested on Cedar
- Maybe change $HOME to $COOKERHOME for more flexibility in the init path
- g4DL messenger update: now can set what gem readout board mode to use in .Mac (gemviz vs gem batch)
- Add movable target ladder (or switcher)?

Win
- new pull request for python scripts
- All scripts are in python_scripts dir under g4darklight now

Sid 
- Updated python code for xgboost training to be easier to use
- Edit .json for data file, then run one python command to run xgboost training 
- Will submit pull request and update readme
- Tested reading model using c++. It works and will implement this to COOOKER

Daniel
- Presentation next week
- Studying trigger hits and gem hits affected by frame and support structure

## March 20, 2025

- Ethan: magnetic field mapping. Holger and Xiaqing both have a calculation, Ethan noticed that there is a scale difference upon closer inspection. Ethan emailed Holger, waiting on answer. Xiaqing did ANSYS calculation with 192 A, we think Holger did 200 A but are double checking what he used for the number of turns and current.
- Laura: put in pull request with the updated GEM hit procedure, and fix of write out mode for the mass reco code. 
- Sid: no updates this week, work continues on the mass resolution code. 

## March 13, 2025

Daniel:
- pull request for stl update is merged
- electron PEEK is updated
- simulation geometry is up to date with the latest solid work drawing ([02/26/2025](https://www.dropbox.com/scl/fo/20mcd4xknkni5z7eaiurs/AO05ouFJAmR8CM_QXx-w9Bw/DARKLIGHT%20PROJECT%20PACKAGE%20FOR%20ARIEL/DARKLIGHT%20ARIEL%20-%20SOLIDWORKS%20MASTER%20MODEL_02_19_2025?rlkey=ixi1gzrkpahnu9ye87z2bf4ex&e=1&subfolder_nav_tracking=1&dl=0))

Bishoy: 
- added switch for GEM readout board (simplified design for visual vs detailed design with readout strips).
- update is on new branch for testing the removal of using .xml
- Cyrus tested the branch. branch will be merged soon after APS meeting.

Gabby:
- trigger setup is working again, will take source data tomorrow, 
- will ask for ARIEL logo
- Win will update logo/image/figure git repo

## March 06, 2025

Win:
- Xavier’s pull request (GEM readout board update) is merged. Will merged Daniel’s (STL files update) soon.

Xavier:
- updating documentation and is going to look at mass recon as well

Bishoy:
- will work on g4DL messenger class

Laura:
- adding “save” mode to save first hit in text file for gem hits.

Sid:
- mass recon, use XGBoost instead, LNN seems to be difficult to tune for us
- Edge events are more difficult to fit. So used data that has wider range than acceptance to train, so that signal range is within the well fitted region
- Working on COOKER plugins for this analysis

Ethan:
- How do we deal with the uncertainties in the field which can potentially change the mass reconstruction? Add uncertainties in GEM dx and dy and see change of mass resolution? 
- New field map is obtained, no jumps. Problem was from power supply, it was not stabilized before data taking. 
- We can’t get the full mapping for the magnets, because it will take a long time. Measurement will be done for the other magnet now. 
- COMSOL calculation match with Xiaqing’s field calculation. 
- Calculation still has some disagreement with measurements . Agreement at pole tip is better than sub percent, at the fringe field is worse, and not uniform. Maybe hall probe only measures 1 coordinate, and so it is not aligned with the axis (not perfectly horizontal for example). Maybe put this in simulation and see what happen to field?


## February 27, 2025

Win
- Merged pull requests. Trigger frame is in. New field is in.
- Mylar should wrap every two paddles, to be changed.
- Xavier submitted GEM readout board update. Two modes (detailed strip mode, less memory intensive plane mode) available.

Daniel
- Will submit pull request for new solidwork model.


## February 20, 2025

Win 
- Had issue pulling latest COOKER update because of the case sensitivity issue of MAC. Problem is solved by moving cooker to a case sensitive volume.
- Will merge all pull quest today
- Will add documentation for COOKER installation

Ethan, Douglass 
- Looking at COMSOL field file, but format is strange, will ask to change to something more readable
- Will compare Xiaqing’s field calculation with field from this file
- Crate of equipments left MIT half hours ago

Gabby 
- Still having problems reading trigger data after switching power supply

## February 13, 2025

Bishoy: Cedar, problem of new branch reading xml 
- Cooker is working on Cedar again
- Found error in reading init files, it is taking longer than it should to run cookers for the new branch
- New SBU undergrad will help testing new branch

Ethan: Magnetic field map
- Strong disagreement at the fringe field area
- Alright agreement at the center
- Jumps at ~ x = 130 mm, z = 80 mm (caused by nearby magnets?)
- Other layers (different y) also have jumps (will check old maps to see if jumps are also there)
- Background field?
- Created question list for Shaquille

Sid: Machine learning on mass reconstruction
- Tried NN and XGboost
- With smearing from physics effect, edge of distribution are harder to fit
- Fit p, dispersive angle vs out of plane angle, with physics and no physics 
- Take out part of the setup to widen data range
- Chi2 vs tree structure 
- Train on signals (with different masses)?

Win: source simulation
- added Sr90 gun, will compare result with data to tune simulation and digitization
- Win and Laura will add more feature to messenger class to be allow change of geometry, trigger type, run number, output file name etc.

## February 06, 2025

Magnetic field map: 
- New field calculation from Xiaqing (pull request from Ethan created)
- New field map from TRIUMF

Xavier: simulation GEM readout plane update
- Hit distribution has no difference
- suggestion: Should compare resolution before and after update

Win: mass recon problems/update
- Bug in real vertex text file output
- Fit predicted ip and oop distributions are narrower than real values
  - Plotting issue?
  - suggestion: Try without multiple scattering

Sid: pull request updated for GEMtrack.xml 

Laura: GEM digit and recon?
- Save hits if energy dep is larger than average ionization energy for ar/co2
- Truth matching: find the closest gem hit that is 1mm within recon hit

Most importantly: Kate’s baby arrived!

## January 30, 2025

Daniel: Trigger acceptance with and without frame
- Using random gun mode (flat distribution of momenta and angles within acceptance) to test acceptance. No big difference is seen between new and old set up.
- Suggestion for next step:
   - Try wider range of momenta
   - More events at the edges. Trigger on edge events to understand them better.
   - Threshold in simulation should match detector setup.

Magnetic field map
- Redoing field map. Previously fiducial mark on magnet is not aligned with the design. 
- Ethan is working on the plotting code to check the latest field map (will be uploaded soon).

Sid:
- Fixing GEMtrack.xml issue for the pull request. 

Bishoy:
- Talking to cedar maintenance people to get libraries we need to get cooker working. 

Win and Gabby:
- Doing source test and source test simulation.

Laura:
- GEM frontend up to date? Jan and Ethan will copy the latest version from MUSE when their computers are on.
- Taking long runs with GEM, stable mostly but eventually crashed.


## January 9, 2025

Note I think it's this date but not certain - notes app deleted "date created"

Report for PP-EEC
Ready to circulate - Ethan will do so
Kate will copy into docx and send to the committee

Meeting timing?
To come back to this after the collaboration meeting when people know their schedules better
Win to take over after collaboration meeting
Thanks Laura for being sim coordinator for the last year!

Collaboration meeting slides
Laura to circulate on Slack in next days

Laura update
- GEM code - ongoing. Non-dispersive direction working pretty well; dispersive direction reconstruction of position still looks biased. Might need more thinking.
   - Some steps are exactly zero energy deposition which messes with reconstruction
   - Even ~eV scale should be enough to register something in reality. Does G4 go that low?
   - Laura to check for threshold in here, and to see whether we are missing any physics processes
- To work with Win next week on to do list and plan
- Magnet mapping
   - Update from Doug: new geometry from Ernie was wrong, ignore? To be corrected later.
   - Ernie also changed coordinate system (sigh). Doug can explain
   - Jan:
      - Good idea to use sensible coordinate system, but need drawing with clear definition of where original coordinate system is, including zero, so we can convert easily
      - CAD model: is the one we are currently using correct? Or has this changed?
      - Problem with simulation was just scaling effect right? Doug: no. Jan: OK fair
   - Go down and look at the magnets to see what there is in reality
      - What does real iron actually look like? Right side + mirror image? Mix of left and right?
      - What is in the MC?
      - What is in the CAD file we are using?
   - Expect an eventual update from Doug but it will be minor because the coils are in the correct spot

Ethan update
- Going to send email around for PP-EEC report
- Otherwise, working on talks for collaboration meeting
- Ethan and Laura will work on the GEMs on Monday/Tuesday next week

Other
- Everything still at Bates. To start crating next week and ship after.

## December 10, 2024

Thermal properties of collimator
   - Maybe having to change the materials anyway? Outstanding point, email thread ongoing. Need Philip’s input
   - COMSOL available at Stony Brook but not UBC or MIT. Looks hard to use. Preference from SBU to not do this
   - Circle back to Thomas on back of the envelope estimate: can we do something easier

Magnet mapping
   - Doug thinks something is still off
   - Laura will send photos of measurement setup

Ethan updates:
   - Q to Laura: status of the GEMs?
      - Haven’t been successfully triggered & read out.
Bishoy waiting on an MR to go in.

## December 3, 2024

Field mapping
   - Doug H thinks miscommunication/uncertainty about coordinate systems?
   - Laura following up with Doug P today
   - Doug H thinks ~ 100 mm shift in x: could show tomorrow. Thinks everything looks fine but with a shift (and bit of amplitude change, ~5% or something). 
      - Looks like Doug P used 200 A, about 5% more current than Doug H used, so that could do it. 

Laura updates
   - Did update central momentum in Geant for newly optimized values. 
      - 11.0 MeV electron arm
      - 17.2 MeV for positron arm
   - Work on GEM digi/reco
      - Bias in x mostly solved by dropping first hit in GEM
      - Win: does this change how we define the track centre?
      - Would indeed work if you saved first hit and last hit, but G4 doesn’t save the exit hit
      - [My internet dropped out]
      - Doug: should have energy because of number of electrons. Us: G4 isn’t simulating shower, it just propagates a single charged particle.
      - Doug suggests we could exclude points with no deposited energy from calculation, but not clear how this interplays with the point above

Bishoy updates
   - Updated config structure
   - Ethan: asking about plugin configuration naming etc
      - Bishoy: in either old or new scheme, when you have a tag looking for library, tells is that’s what it should be
      - To add: sensible error message if lib file doesn’t exist
   - Ethan: used to just call init files in cooker source directory. Is that being changed? 
      - Bishoy: I think so - because in principle you can run cooker from anywhere. So should be able to do with whatever is installed. So this should solve that problem
   - Default is to not use XML
   - Cedar problems persist
   - Ethan: speed test for a similar config? To do.

Does anyone know how to use Ansys?
   - Xiaxing does, and is at MIT this week. She has not got experience with heat stuff specifically though, she works on magnetic fields
   - Doug suggests COMSOL is a better fit. They used to have people who knew how to use it but not anymore
   - Jim does thermal modelling but has been told to ignore us
   - Mike might be able to find someone at UBC but doubts it
   - Software: Laura thinks we get ANSYS but not COMSOL through UBC
   - Mike: can we just do this experimentally? Maybe - to bother Thomas about it

Magnet stuff
   - Some discussion; I had to leave. Seems conclusive that shift looks likely, though


## November 26, 2024

   - Cancel the integration meeting due to American Thanksgiving

Win update
   - Added documentation on coordinate system to the sim doc (yay!!)
   - Updating histogram type for 2D hosts?
      - What about naming scheme? 
      - We seem to be talking about a fast TH1 wrapper that Jan wrote and whether it’s still recommended or not
   - Do we want histos for floats or just for doubles?
      - We want double as default for sure
      - Floats can be needed for higher dimensional histograms where we otherwise eat vast amounts of memory, but should be used with careful consideration

Bishoy & Sid both no updates today
   - Request that Bishoy actually present the new structure at some point
   - Daniel wants to know if we have done a study on particles bouncing on the collimators
      - We haven’t; he could if he would like. 
      - Conclusion: worth a study

Quick look at the magnet results
   - Laura to possibly follow up with Doug to just extract other coordinates
   - Otherwise need interpolation - she’ll try that first
   - Once we are happy, can get back to Shaquille to do the rest


## November 19, 2024

Welcome Xavier

Laura
   - No general updates
   - Revived studies into GEM digi/reco
   - Will look at Win’s pull request shortly

Kate
   - Status update on SAR
   - All that’s left is gas monitor question and getting number for Angela’s doc

Ethan/Win
   - Win showed some slides on her pull request which should enable plotting with event weights in Cooker (yay!)
   - Separate update on effects of displacing GEMs from the focal plane:
      - Changing in Y (at least downwards) has not much effect until you’re off by around 4 mm. At that point the mass resolution is significantly worse.
      - Will check upwards movement next

Sid
   - Working on tracking. 99% finished with creating plugin “GEMTrack”
   - Electron off center
   - TODO: Need to update magnet settings to center electron arm
   - Next: investigate disparity in number of projected and real hits
      - Energy threshold for what makes a hit in the trigger
      - Hits that hit edge of paddles don’t make enough light to make a hit, or hit at an angle on the edge
      - Multiple scattering in last layer of GEM
      - GEM and trigger simulations are not exactly tuned, but this seems plausible
   - How does the actual algorithm work?
      - Function that takes all the hits
[Kate had to leave for another meeting.]

## November 12, 2024

Laura
   - Pull request letting Midas work with the Hampton GEMs

Win updates
   - Daniel updated collimator from steel to tungsten in the simulation
   - Tested to see if it changes anything

Ethan
   - Greg’s email about what radioisotopes are we producing - CNSC might ask. He may look into this.

Bishoy
   - Rewrote the config in yaml
   - Working on making everything work nicely

## November 5, 2024

Laura
   - Working on getting the computers on the network
   - Returning the dead motherboard today
   - Wobbles mitigated in the exclusion plots

Win update
[My wifi disappeared]
   - Talking about the field map - hard to identify the point we want
   - There’s a transformation of coordinates in the code that could be used to interpret this
   - Could pull field file from G4 and use it to make a text map basically
Doug’s files cover this info
   - We just need diagram of what his unit system correspond to and then we should have what Doug P needs
   - Doug H to send diagram of the coordinate system

TransOptr vs FLUKA
   - Beam sizes + angular spread in x and y is tricky - difference in emittance implementation
   - FLUKA also swapping some coordinates?
   - With scattering, comparison looks a lot better now
   - If you look at GEANT distribution without cutting any particles it would look more like FLUKA. If you trim escaping particles the match looks better. FLUKA can’t really do that
   - Ethan: G4 does full multiple scattering all the way out to non-Gaussian tails. Transoptr doesn’t do any multiple scattering, you just give 2 sigma to Transoptr. For which 6 sigma = 3 x 2 sigma. 
   - Aveen: you expect a discrepancy at large beam sizes because of the difference in description of the magnetic field
   - 6 sigma in plots is just a visual aid?
   - Conversation got very confused. Jan insists we need to fit this with a series of Gaussians and can’t use RMS (why?) 
   - We decided to call the conversation here and come back to it later

Sid update
   - Showed a hit map for trigger plane I think?

Doug update for tomorrow
   - Welding starts tomorrow
   - Downstream bellows too
   - PEEK in MIT shop but will vacuum test on the chamber as soon as it’s in
   - Should be able to ship in next 2 weeks
   - Collaboration meeting in January? 2 days? 3?
   - TODO Kate: send email to propose Jan 15 date

## October 29, 2024

Laura update
   - Updated exclusion plots look good
   - But with post-swap fix to MainzGen, we are looking at 21/21 not 20/20 for arm angles

Ethan update
   - When doing comparisons between TransOptr and FLUKA, there is beautiful agreement between the two in x coordinate but only OK agreement in y axis. Had some memory about discussing in the past but couldn’t really remember the cause so wanted to dig into that
   - Possible sign issue in one of the quads, one dimension only?
   - Maybe a useful test is turn off scattering but leave all the magnets on?
   - Aveen to send paper draft to Ethan for comments/input

Win update
   - Has some undergrads working on G4 model and improving it
   - Also updates on GEM readout software
   - Students will be encouraged to attend

Bishoy update
   - Submitted MR
   - Laura trying to test it but it’s taking forever

## October 22, 2024

K joined at 9:07, missed earlier discussions

Laura update
   - Showing updated limit setting plots
   - Discussion/commentary on peak shifted to the left
      - Central momenta optimized for 17 MeV
      - Could be a question of acceptance interplaying with boost
   - Advantage at 17 from either lower beam energy or optimizing for higher energy? Laura can investigate

Computers?
   - Needs a few days to install stuff. Next week at a conference in Japan so that would be ideal
   - If we could get them together this week it might be ideal, and get them connected so he can log in
   - Jan account
      - TODO add jan as a visitor again
   - To get the computers on the network, need to assemble, then submit ticket to IT.
   - Kate and Laura to build computers tomorrow!

Magnet status?
   - Reach out to Stores and see if we can figure it out. Mike TODO

Chamber status?
   - Weld needs to be contracted out

## October 15, 2024

Central momentum optimisation done
   - Changed central momenta slightly but limited impact on exclusion plots

Working on GEM code update so that it actually works

Beam centering impact: +/- 2 mm?
   - 0.2% impact in mean from shift of this size. We can handle that.
   - Jan asks: how accurate is the collimator in the model? Is it drawn correctly?
   - Doug: thinks yes
   - Should change collimator material to Tungsten
   - Reminder that acceptance is +/- 1.35 in angle
   - 358.85 mm from target centre to front face of collimator; collimator is an inch thick

SAR 
   - No dose in Area A
   - Out of 2e8 primaries, 4 or 5 made it into the tunnel under the dogleg and nothing made it to Area A. Would probably have to do 1000x stats to get a single thing coming through that wall 
   - Mike: might need to add small hut just for power supplies into the hall? Still doing calculations for this. 

Bishoy needs to submit a ticket to Cedar


## October 8, 2024

Jan and everyone at DNP

Some discussion of layout of beamline model, which looks nice

Mike trying to measure cable length from distribution board to trigger boards, got about 1.5 m and thinks we need 2 m or 2.5 m cables.
   - Depending on how circuitous a route you have to take, 1.5 m should be fine. So 2 is safe it seems, and 2.5 could be tidied up appropriately.

Laura finished central momentum optimization and has better numbers
   - Will document as well as add to the rest of the MC
   - Getting GEM files from Hampton into Cooker. Needs to integrate with Muse stuff.

Konstantin thinks it’s soon time to move the computer to the lab in the MOB and try to read both trigger counter TDC and GEM data. How close are we to being able to read out the GEMs and compare tracking locations?
   - Need to lean on Hampton to get us instructions that can get this running
   - Getting a readout error that seems to be causing some issues that they don’t see
   - Config thing? Physical NIM crate thing? Laura had gone back to using the pulser because she was getting readout errors with the trigger they had set up.
Laura to focus on it this week and the week she’s back, and that should line up
   - Same software as Hampton; they don’t see a problem but we do
   - Timing is set somewhere else so that could be the issue

[Missed stuff for a bit when my wifi failed and kicked me out]

Bishoy: has a working-ish cooker that is not xml based at this point (yay)


## October 1, 2024

Laura updates
   - Has 13@30, looks like we need ~2000 hours at the moment
   - But doesn’t have properly optimized central momenta, and this is 30 not 31
   - Also not updated mass resolution
   - Jan: used 125 keV as 2 sigma, not 1 sigma, when he was doing it

Win updates
   - Results similar to last week for mass resolution - looks small
   - Need to check field modelling, GEM position
   - Other than that, what we are seeing is a factor 4 improvement
   - Studies of energy & beam spread impact on mass resolution:
      - +/- 1% sensitivity in momentum has essentially no impact on mass resolution, but does change mean value by around 0.05 MeV
      - +/- 0.4 mm in beamspot size has basically no impact in x; increases mass resolution by around 4 keV in y (still fine)
   - Talking to Thomas about how much we expected it to fluctuate and he said 0.4 mm was a worst case scenario
   - Impact of energy precision is only in calibration - if we get calibration right, the rest scales
   - Happy with asking us to give the energy to 100 keV precision

Ethan update
   - Jim asked for extra FLUKA with varied GEM shielding, happening now. Trying front face but not sides at the moment
   - Investigating lead wrapped beam pipe rather than box around GEMs which was an original Chris idea
   - Haven’t heard anything from Roger since last week

Bishoy update
   - Just continuing along

Sid update
   - Tracking progress: made a plugin but having trouble setting up the header files. Going to talk with Win to get help after the meeting.

## September 24, 2024

Ethan
   - SAR sent off to rad safety people and waiting to hear back from them
   - Kester is anxious for us to be done, waiting on rad safety so hopefully that’s some pressure
   - Beam profiles sent off to Aveen

Sid/Tracking
   - Do we need tracker?
   - Need to know angles, probably don’t need MUSE tracker
   - Keep same output class structure, don’t need all the minimization stuff.

Win
   - See slides on git
   - Why x doesn’t make it worse, 2 angles and left right into the spectrometer, can’t do up down because of the optics. 
   - Would this generally be true for any dipole? Yes.
   - Conclusion: doesn’t really hurt us, only increases from 29 keV to 32 keV
   - As long as we know what it is, we’re fine don’t want BPM to go away
   - Laura todo: ask accelerator people what the expected fluctuation is
   - Old fit was worse due to the bug in the previous code, the new fit is higher order, and the new field seems to be more concentrated

GEM
   - Currently outer layer in the simulation is aluminized mylar, think it is actually Kapton. Will verify and change.
   - Doug: it is Kapton 50 microns.

## September 17, 2024

Laura
   - Worked on MainzGen throughout last week to get the updated sensitivities etc
   - Found bugs with David’s implementation but seems fixed up now. Going to push changes and keep working on plots.
   - PEEK in progress

Bishoy
   - Moving away from xml basis for cooker config

Win
   - Still working on resolution study but has some preliminary results to show
   - Generated histogram looks weird - wide and peaked on the left hand side
   - Still using the text file as input here, maybe there’s a bug in it?
   - Need to generate delta-function style masses in the generator in order to get accurate assessments of resolution here
      - For now not including detector resolution effects - requires e.g. progress in GEM sim, which can be done but needs more time

## September 10, 2024

Gate review
   - Discussion of to-dos before Friday
   - Laura has added beam spot to G4
   - Need by Friday, so will use current MainzGen samples and see how affects mass resolution
   - Laura is having issues with MainzGen updates. Central momentum code is not returning the right value and unsure why.
   - Jan is unconvinced the kinematic changes are correct, wants to run with old files for the gate review

GDML updates to G4
   - Helpful for translating hits to the global frame
   - Example is in the trigger digi code
   - Available geometries are in Geometry.h
   - Win will add example of local to master to trigger code

PEEK
   - U channel works better if shielding can be applied or trigger can be moved a bit
   - Jim is hesitant to say we can put lead on there, magnet will tip over
   - On a time constraint, need to finalize
   - Tables as designed will not let it tip, but can’t make tables bigger because of camera boxes
   - Laura will run sim to see how little lead we can get away with

Other
   - Xiqing has new field map. 60 turns instead of previous, current now 200 not 225 A. Magnets are capable of higher field. Scaling factors will need to be updated.

## September 3, 2024

Laura/TRIUMF
   - Got the PEEK in

SBU
   - Some library path issues with Giant
   - Bishoy anticipates an update next week

MIT
   - Bates engineers have assembled dipole 
   - Going to have it up here “by November”
   - Ethan ran FLUKA. Quick summary is that under all conditions in which DL plans to run (Carbon target a range of energies from 10 to 30, Ta from 27 to 30), there is no current that would cause a radiation hazard that wouldn’t also put more than 10 kW on the dump. Last thing to check is 27 MeV Ta but given that everything else has proven to be safe it should be too
   - Goal: schedule safety review by end of this week


## August 27, 2024

Meeting schedule
   - Kate TODO: send Newdle for both meetings for the new term. Be sure to start at 8 am Vancouver time in options

Stony Brook update
   - Issues with GEANT code - doing weird stuff on WSL where the field file doesn’t load or else uses 13 gigs of memory (??)
   - Win is seeing memory issues on a Mac too
   - Laura verifies re-downloading the file and checking it is correct
   - This looks like the problem. Laura walking him through fixing it

Jim
   - Showing new horseshoe-shaped PEEK design
   - To send file to Laura for testing - Jim would like to know if it could be less deep

On the SAR
   - First draft to go to Roxana, Roger, Jon today
   - Still outstanding is table of maximum allowable current for 30 MeV on Ta, 10 MeV on C, etc so we can include it

David updates
   - After all these tests, still no solution moving forward.
   - Concluding that MadGraph is not suitable for this job.
   - Going to do now: write a doc with everything we’ve tried (thank you!); add comments and put on git
   - Went over MainzGen again. Kinematics code is correct; problematic part is xsec code. So the thing we would need for a cross check is cross section code. Madgraph could do this; other options are few. 
   - Waaaah
   - (Kate still confused about why Ben’s had decent stats. Compare?)

On the momenta selected for the GEMs
   - Numbers-wise, what’s being selected peaks slightly higher than we have the arm set to. Tracks mostly in 11 to 12 MeV range
   - However, after weights, the distribution does peak in the middle - so likely difference is that the visualisation of the tracks is unweighted but the averaged distribution that peaks at 10.6 is weighted
   - Nonetheless, with this at 10.6, are the tracks inside acceptance? Win will show us
   - TODO Laura and Win: need to be applying the weights in the Cooker outputs

Magnets to be shipped to TRIUMF in the next ~3 weeks
   - Can we map the magnets when they arrive?
   - Yes, likely, but we need Thomas/Stephi/Marco/Shaquille to do it. Stan wants to help. Get Stan and Stephi to coordinate?
   - When they ship the magnets, Ernie has volunteered to come out to the magnets to help with assembly. 
   - Power supplies are not going to be the final ones. Not shipping power supplies. 200 Amp power supply, 20 V on short cable (yikes, need to find)
   - Need hooked up to water for testing as well (yikes)
   - Do we need the stands? I don’t know
   - TODO entire TRIUMF team


## August 20, 2024

FLUKA goals
   - Ethan: maybe back from vacation
   - Question about FLUKA viability - catch up afterwards

Visa for Sid
   - Going to want dates - blanket for November
   - Needs letter of invitation with dates as whole month of November, and could add that it’s foreseen that he’ll come back from time to time throughout the experiment

Questions from MIT
   - Connections for BPM? -> Solved by photo
   - Steerer model needed - extract in solidworks/step and send

Discussion with MIT
   - Putting regular PEEK in the positron arm and fancy PEEK in the 36 degree electron arm
   - To send new design to Laura

Win updates
   - Want to look at events at edge of trigger
   - Looks like the wrong momentum setting for the spectrometer
   - Unclear what these are set for
   - 10.6/30 and 18/30 should be nominal values
   - Currently seeing 10.0 and 18.0 - adjust initial value to 10.6
   - How many hits are at the edges? Not too many. Win showed bar 3 on the positron arm and the vast majority are fine.
   - Request to Win: send us slides? Yes :) 
   - Win and undergrad are working on adding plastic on edges. 

Sid update
   - Working on GEM tracking code with Jan

David update
   - Madgraph still not working well. Went up to 100 GeV in energy and went down in mass of target particle to electron mass, and neither of those gave us a result. Most events he’s gotten is 80 out of 100k. Took forever on the computer he’s doing the simulation on.
   - On laptop, working on trying to figure out where exactly the problem is, separating out the different diagrams to see what happens. I.e. is it Bethe-Heitler that is the hard part?
   - Last thing he can try would be do it as a collider experiment (not fixed target), but then we can’t generate something comparable.
   - Is there something else we are just doing wrong? Maybe?
   - Jan: make the cuts bigger? David: already very big.
   - Jan: if there’s no cuts the full phase space should be allowed and everything should be accepted.
   - Play with this more? David showed us cuts: 
      - Play with theta definition? 0 to pi? Try 179. Could be calculating a cosine and going back to zero, or something

Need to validate that we have correct energies etc between generators and simulation
Win had to go up to 11.5 MeV to get the tracks properly entered
Bishoy can think this through with Laura
Validate energies
   - TODO Laura, Bishoy, and Win when Laura gets back


## August 13, 2024

GEANT updates
   - Win: Lots of signal traces. Shape doesn’t change much, but very big range in energies here
   - Looks like real cosmics have a much bigger range of energies than is in Win’s sim
   - Question from her: this is in channel 2, which TDC channel is this in the output files?
      - Gabby: will check in person and let her know, it’s down to some crazy cabling
      - Gabby: also will send along a newer root file to have something to compare to
   - Win: can we cross check with a source?
      - Gabby: we can, but they’re very similar. Will send a root file from each, though.
      - Mike: remember the source has other problems because you go below 2 MeV. It’s a beta spectrum that goes down very low. But energy loss from a low energy electron is not very different from a high energy muon
   - Mike: now raising question about what we would lose in solid angle if we added more structure at the ends of the scintillators.
      - What happens if we lower length from 17 cm to 15 cm? What fraction of the hits are near the ends of the scintillators?
      - All the tools to do that study are there, just need to do it
      - First order: hit map so we can check number of hits
      - 2 cm above is correct
      - Length is using engineering drawings, and seems correct
   - Story: nothing this week

Bishoy & Daniel
   - Daniel writing the recipe to run the GEM analysis plugin
   - Ethan: is this cluster finding, or higher level stuff? Bishoy: higher level. Not tracking yet, more stuff like energy profiles. Ethan: should be using gemini cluster finder. Laura already working on that?
   - Sid is putting in tracking code (huh!)
   - Win: once you have the digitization, the rest of the code should just work. So if Laura has the digitization working then they’re basically sorted out. And Sid will work on tracking
   - Conclusion: everyone from Stony Brook needs to talk to each other. A local meeting on this might be helpful. Win to remind Sid about these meetings.

David update
   - Tried what Jan suggested and ran 100 GeV, and it takes forever. But even at 10 GeV it did not give a significantly higher yield. Got 500 accepted out of 100000 simulated events, but it’s not enough to actually learn anything. 
   - Otherwise, looking into how to solve the phase space integration problem that Jan explained. Hoped to speak to him some more but he isn’t here, so will send him an email for a chat this week. Initial step size setting probably not working.
   - Got an answer from PRAD that they are using a generator that is just electron scattering and brem without pair production so the direction there wasn’t helpful

Ethan/FLUKA
   - Poked around comparing FLUKA to TransOptr where there was a small difference in the vertical distributions.
   - Tried a few things and nothing worked.
   - Not concerning, but an open question.
   - Otherwise, not much


## August 6, 2024

General
   - FLUKA update: going to Roger; Roxana is going to handle that as well as review SAR
   - SAR is kinda okay at present

Updates from Win
   - Working on triggers; could use more waveforms.
   - Gabby can get her ~100 but not more

David
   - Doesn’t seem to matter what he asks for, he still gets the same amount of events out
   - Stats are garbage
   - Possibly could try a ton of tiny parallel runs
   - Possibly could turn off unweighting, which he thinks is potentially the problem
   - Jan: this is exactly the same thing they saw. At low energies they eventually gave up. Problem is the Bethe-Heitler cross section is so strongly peaked: 8 or 10 orders of magnitude in a degree. It just can’t hit it.
   - Many more solutions that fulfil the kinematic cuts but don’t give you cross section
   - Solution for comparison was to turn everything up to higher energy
   - Jan suggests: ask someone from PRad who is safe? Any names?
   - David will email mailto:afanas@email.gwu.edu and ask what kind of simulation they’re using on PRad

Story
   - Switched to basic mode, firing electrons at target
   - Was able to run 100 million events (1e8?)
   - Looking at order 10^4 Gy only
   - Any vertical error bars? Not at present. Maybe Geant calculates some errors?
   - Ethan: depends how well Geant knows these low energy cross sections. From what he’s seen the model with shielding in actually has higher dose. Ethan finds photons give the biggest dose followed immediately by neutrons
   - Story has no cuts on particles depositing energy in APVs. Possibly ignoring low energy neutrons
   - Check physics package and see if he can understand the low energy particle inclusion and scale


## July 30, 2024

PEEK
   - Doug still wants to talk about the PEEK
   - Wants to see it get down at least as low as Laura’s best design. Currently around 50% worse. Best design is 210 kHz and Jim & Doug’s best design is 290 kHz.
   - Waiting to talk to Jim but Jim is busy; Laura is going on vacation on Tuesday
   - Win could probably do it while Laura is gone. Doug expects this to be necessary. Laura will train her.

Gem position work
   - Laura’s update merged
   - Did we figure out which distance from window to GEM is correct? Doug will check. Thinks we want them as close as possible to the window. Michael might complain because the foil could touch the flange but let’s try it
   - Doug thinks his simulation has 10 mm

Trigger work
   - Win got nice displays working in DAWN
   - Added cosmic sim to compare to our real data: 2 GeV muons roughly vertical
   - Still too narrow ToT
   - Has discussed getting more scope traces with Gabby; she’ll do that
   - Is threshold really 80 mV?
      - So far yes, but Gabby will study lowering it soon
   - Acceptance study for trigger: need to figure out best proper position for it
   - Should we revisit optimal central momenta? Yes
   - Jim is currently looking at support design. Have a plan. Now need to get trigger holder to them.
      - Need to get the fans in there too; they’ll add weight.
   - Doug talking about getting rid of some APVs again. Thinks we can get it down to 9

About the model and moving to PMQ ordering
   - Doug to follow up with Jim about where we are at in filling the gap. Jim should phone us if he is still confused. Doug to confirm a time estimate to Kate right away so Kate can 
   - Can Shaquille train Angela to do the magnet measurements?
   - Tasks for Angela:
      - Can help Gabby with scintillator wrapper
      - TRANSOPTR side work of comparing FLUKA beam profile and TRANSOPTR beam profile. Simple things to try would be playing around with multiple scattering and seeing if it makes a difference.

About the safety report.
   - Still no Max K
   - Rock had said Ethan should schedule things with him and Roxana once things are coming together. Should talk to Roxana and find someone else to look at this. TODO Kate: go talk to Roxana

Story
   - Showed some plots
   - 30 MeV but not sure of mode. Has to go back and check that

GEANT status
   - Need Joe to make useful step files not one big block of everything, please

David’s MG5 update
   - MG5 does include ISR Feynman diagram, it was just drawn really weirdly so it was confusing
   - Went ahead and implemented new model which actually was super straightforward!
   - Cuts are also successfully added in the FORTRAN code
   - Only thing left is additional Python script layer in MG5 that somewhere checks if all variables included in the FORTRAN code are defined somewhere else, and it’s complaining that they’re defined twice now.

What should we do about the carnet?
   - Talk to Barry. Think it’s been taken care of but at some point the carnet has to be sent back to the company that issued it in the first place, with the receipts and stamps and stuff.


## July 23, 2024
Ethan
   - SAR is in progress, Ethan is adding figures for FLUKA
   - Aim is to have draft by August 2nd  for informal review to make sure everything is in there. ~25 pages. 
   - Still have not heard from RPG person who was supposed to review FLUKA code

Stephi
   - In progress: Aveen’s internal note is in review for beam optics
   - Design review will be internal get together sometime next week
   - Need wrapped PMQ measurements before we order

Laura (G4 GEMs + PEEK update)
   - See slides on github
   - Ethan: still plans to package entire spectrometer arm into one part? Laura: maybe eventually, want to finalize trigger position first.
   - PEEK: can put lead to mitigate the e+ arm rate
   - Still want to try to reduce the e- arm a little, Laura will send along where the fails are

David
   - Still working on MG5 to generate something we can compare with MainzGen
   - Some Fortran issues
   - Got the code from Jan, which was MG4. Uses a model to replace SM with heavy ion model, but MG5 can do this natively. HI mode imposes a proton PDF that is deformed on both particles. Initial state pair production does not work as intended, have error message setup. Electron PDF needed, but can’t overwrite the PDF applied by HI mode.
   - Theorist at MIT: Jesse Thaler. David will send him an email.

Story
   - Frame not in yet (Laura todo)
   - Ethan took a look at the thesis sent around by Michael, they are pretty rad hard
   - If we ran for 30000 h you may see some effect on the APVs
   - Story will keep working on getting the worst case scenario dose

## July 2, 2024

Ethan et al
   - Complete agreement between TransOptr, FLUKA, Giant!!!!!
   - Distances are all in agreement
   - MIT-Bates shielding can be decreased
   - Really wonderful news.
   - Kate working on SAR
   - Question: validate with Max from RPG?
   - Ethan notes about collaboration meeting: is coming in person!!
   - TODO Kate: contact Max from RPG for sit-down while Ethan is here

Magnet purchasing
   - Stephi is checking with Thomas

Angela
   - Re-checking solutions with new beam size

Bishoy
   - He and Daniel working away

David
   - Found NaN error! To do with beam geometry, but we aren’t using it anyway so we can just turn it off. At 2 billion events with no crashes. Looks good!
   - What Jan said last week: e2out was the original pass. This makes sense in the context of QEDBackground.
   - To validate, back to trying to compare to Madgraph.
      - Diagrams don’t account for iSR
   - Switched to heavy ion target
   - Seems like Madgraph is really struggling with the ISR implementation 
   - Jan has a very old version that might be adapted to do better?

## June 25, 2024

David:
   - Got radgen working a week ago, but some additional problems came along
   - Started working on putting together the python scripts
   - Ran into radgen issues 
      - Is it correct that Radgen generates a positron beam with a positive energy? Jan: yes this is a feature not a bug.
      - Mainzgen: correct was “post-swap” - the electron vector.
      - Jan is skeptical: shouldn’t QED background care if this is an electron or positron?
      - David: no that’s not what this means
      - Jan: but it is considering the beam electron also
      - [lots of digging through the code to check this] Looks like e2out needs to be the electron because it can be swapped with e_out (the beam electron)
      - What really distinguishes them then is what happens in the acceptance check - in that sense we define which is which
      - noecut cuts only on e2, so that says e2 is the positron and e1 is the electron
      - So David actually has to check carefully what antisymmetrisation in QEDCalculation is doing to see if this is right
      - Looks right now like putting the wrong one in is just swapping from e1=electron in IntegrateQED to e1=positron in QEDCalculation
   - Request from Doug that we fit this in as a talk at the collaboration meeting
Bishoy & Daniel?
   - No updates yet, but Daniel has started writing an analysis plug-in that can be used by everyone down the road.
   - Bishoy is porting in some Gemini stuff from Muse. No idea how they look but will try to get them in.
Win: 
   - Gave an update on trigger digitisation last week and got some suggestions. Will prepare an update for the collaboration meeting. 
Story: 
   - Struggling with some software. GEANT crashes
Aveen
   - Got the 31 MeV run done. Showed last week with the locations moved. 
   - Realised in last meeting that Angela has been using different multiple scattering for other energies; hadn’t been doing that for her studies, so will introduce that now. Angela is going to give Aveen updated scattering angles.
   - Getting numbers to Ethan: on the to do list to get it him. Got a draft document ready to go on everything, but wants to get it approved at TRIUMF before sending to the whole collaboration.
   - Angela doesn’t have mag field files yet but could make them. Would be nice for Ethan to be able to check those too. 
   - Doug: if we’re considering doing the commissioning/calibration with lower fields & carbon target, would be good to have those FLUKA calculations in hand as well
   - What can we do now?
      - 20 to 30 in carbon
      - Doug is not happy with it
      - Kate proposes trying some other data analysis based way to do the calibration; Doug is not happy with that either
   - Ethan: what is the lowest current?
      - Can’t detect lower than 5 microamps



## June 11, 2024

General
   - SBU has a google drive we can use for file sharing

Beam optics
   - Has something that looks pretty good, but needs to do checks with the target out.
   - Can set up safety review and gate reviews shortly but would like to see at least things in hand for Ethan first

SBU
   - Bishoy: still doing EIC school 
   - Student Daniel (2nd year undergrad) working on DarkLight
      - Showed some nice histograms of hits in GEMs
   - Win working on fine-tuning scintillator digitisation. Getting some waveforms from Gabby to model the output a little better.

Absences
   - Ethan going to a conference next week
   - Laura will be at ISOTDAQ
   - Kate to do next two weeks of meeting


## June 4, 2024

Laura update
   - Cleaned up sample generation but Cedar is down

Beam optics
   - Aveen waiting on numbers from Jim and Joe. 
      - Jim will get the numbers later today
   - Angela
      - Bunch of good stuff, but mostly for the carbon target.
      - Has arrangements that work with the old code, will update
   - Reminder to everyone that we may not be able to use what she is doing if it requires a vacuum break

Ethan question to Doug
   - Joe made some slight changes to the shielding
   - Looked at most updated STEP file (May 20th) and confused about what he’s seeing. Black is lead, what is the green? Why don’t they go all the way up or down?
   - Doug: borated poly doesn’t bend easily, need to machine it to fit around the rectangular beam pipes and the circular one. Joe was trying to find an easier solution. But should just extend the lead all the way down and the poly all the way up. Otherwise good enough.
   - Ethan: that’s what he already did and gave to Joe; wondering why he had changed it.

PEEK
   - Laura waiting on shape from Joe to try
   - Doug: Jim was also going to look at Laura’s suggestion to see if it works. That is maybe what Laura has in mind
   - Discussing the channel - will test

Win & Bishoy updates
   - Win has been focused on EIC lately, but will be back to trigger shortly
   - Bishoy going to test out new MC samples and see how they look

Doug
   - For integration meeting: Doug made an Excel spreadsheet with who is responsible for what


## May 28, 2024

Samples
   - Laura has first versions up on Cedar
   - Slides define what weights are

Beam optics discussion
   - Aveen: Transoptr defines initial and final edges of magnets, and they do not correspond to the physical magnet edges. Actual final shift is around 5 cm?
   - Goal: everyone defines distances from crossover point?
   - Length of beamline in Transoptr = length of beamline in real life, but magnet is represented by an effective length not a real length
      - Physical length of beam path + effective length of magnet
      - Jan is worried that the Transoptr representation of the field effects is therefore not really correct
      - Aveen showed an image demonstrating that the effective edge of magnet doesn’t mean end of field, rather a sort of inflection point as field drops towards zero
   - Next steps:
   - MIT model has proper physical size of the magnet
   - MIT model has proper size of chamber and whatnot
   - Need MIT numbers from cross-over point:
      - Cross-over point to target
      - Cross-over point to end of bolts on the flange connection downstream from chamber
   - Kate and crew will go down to e-hall and measure some things
   - Doug: can the cross-over point on the dipole be surveyed? Kate: doesn’t really matter


## May 21, 2024

   - Got updated location for detector

PEEK studies
   - Discussed electron arm last week
   - Going to play with positron arm today and give something to Jim tomorrow
   - Doug: demonstrates that sides don’t need anything special
   - Conclusion: try making channel in the middle for the e- arm

Updates on the low-energy beam lines
   - Angela: was able to get the carbon scattering angles
   - Put those in and found some orientations that should work for 1 micron carbon at 20 MeV and at every other energy as well
   - Will have updates with plots next week with the new shift number

Framework (Bishoy)
   - Needs some tests

Ethan
   - Needs updated optics. Hopefully have something next week.
   - Some issues with TDR - debate about what we are meant to be using
   - Agreement to use the old (original) one (owned by Richard)
   - Agreement that Ethan can remove old text


## May 7, 2024

Conclusion re meeting time: no objections

Laura on the RadGen cross section issue
   - Showed some slides on the situation
   - What we’ve done up til now is correct
   - Matching cross section to documented values? Need to check still. 
      - Simulation doc does not match TDR and is probably more recent

Win on trigger sim status
   - Will be away next week to graduate (yay!)
   - Very helpful slides; we should make sure they get posted
   - In trigger, added two recipes: one for digitising simulation and one for analysis. Analysis should work on data or simulation.
   - Very nice implementation of simulation digitisation based on real detectors
   - Question: is 160 ps the time difference or time resolution? Mike: thinks it’s time difference
   - Resolution is coming out somewhat too good. Mike thinks Landau spread probably not being correctly accounted for.
   - Mike: can share some signal shapes. Gabby will look in the Overleaf and try to send something.
   - For now, code is good to go if we just want to know if there’s a coincident hit in the trigger.
   - Question: counter naming.
      - Move to a near the beam and b away from the beamline for the sides
      - Otherwise keep Win’s naming scheme with e/p and 1 to 8 (or 0 to 7)
   - Win can try increasing resolution.

Aveen on beam optics
   - Design document with no cutting & shifting is in internal circulation
   - Tomorrow Jim will show solution that modifies beam pipe upstream of scattering chamber but is not sufficient by itself; will see a move downstream of about half an inch.
   - Order of operations: wait for confirmation from MIT on exact location they need, then Aveen will work out modified optics and update the design note.

Bishoy on framework
   - Weird root issues. Working on it.

Doug
   - Cameron was doing the work on simulation the elastic events.
   - Time we need to finalise that.
   - Laura and Win will meet to discuss making some PEEK shapes. Win can make those and upload before vanishing
   - Still need someone with spare cycles to run it.

Resolution studies from Cameron
   - Documented in slides from a few weeks ago
   - Should go in TDR
      - Ethan working on bringing TDR up to date
   - Can we get Cameron’s stuff into the sim document


## April 30, 2024

    - Laura: working on some centralized MC samples, almost done, just ironing out some kinks.
    - Ethan:
       - has most recent magnetic field file from Aveen, but not focusing in one coordinate in FLUKA
       - Think this is an issue with the translation from Transoptr to FLUKA
       - Laura TODO: will check in G4, haven't run with target in for the latest model yet
    - Other beam optics:
       - The plan to shift everything won't quite work, as supports for the magnets/beam diagnostics will interfere. Will have to do some combination of shuffling and chopping the beamline pre target chamber. See also the discussion in the main meeting.
    - Win: adding scintillator digitization code to cooker, just finishing up
    - Bishoy: Debugging some issues with G4 root input files instead of the .dat files we were using before
    - Ethan has made a Dropbox for Joe to put solidworks and step files. Will send around a link to anyone interested.

## April 23, 2024

   - No-target beamline optics now matches perfectly
   - Aveen should have sent to Ethan a preliminary version
   - Issue raised by Doug: no bellows upstream
      - Aveen needed to raise the same point
      - We need to fit in a bellows and a steerer
      - Alternative: cut spool piece off to make space for a bellows, and re-weld
      - Don’t have a design review for chamber
      - If we put a bellow in there and everything moves towards dump by this distance, would that work?
      - Ideally we need to gain about 4 cm upstream. Possible challenge is collimator opening.
   - Can we please get 2D drawings of chamber posted somewhere?
      - Doug will talk to Joe after this meeting
   - Aveen to send code to Ethan
   - Bishoy and Ethan mucking about with some merge requests
   - Ethan will put code on Git if he can (Bethe-Heitler vs Moller?)
   - Story: visualisation issues in QT6. Working on it

## April 16, 2024

Cameron updates
   - Kind of froze resolution stuff for now; Cameron’s instructions work and it runs

Story
   - APVs have been coded up but not pushed, because Story wasn’t working on a fork 
   - Wants to know how to work around incoming MR that will move the repo he is working in
      - Laura: move will maybe happen in a different branch for now

Aveen
   - Got some help from another member of the group. Familiar with G4Beamline; could give second (third?) opinion
      - He implemented it in G4Beamline and spotted a bug while doing so
      - Still an odd scaling factor between the two, but at least everything kinda matches more now
         - Scale factor scales field for PMQs by 1/(factor)^2.  EMQs are fine.
      - Thomas implemented TransOptr element initially. 
   - What was the error? Just a typo fix that introduced another typo
   - More or less ironed out location of different elements with Stephi. Thomas wants design review before ordering magnets
      - TODO poke Thomas about scheduling this design review meeting.
      - TODO can we send field to Ethan?
         - Aveen: wants to check the confusing scaling factor first
         - Ethan: would like file already if we can get it
         - TODO Aveen: send Fortran file to Ethan

Ethan
   - Nothing materially changed with chamber updated

GEMs discussion
   - Laura showed some slides
      - Double peak: consequence of channels saturating. Is it due to cap she identifies? Jan: yes, set close to a physical maximum. Readout electronic can only read out a maximum value. So there is no way to improve it in the code.
         - Leave it or update? Leave it since it’s what the ADC really does.
      - Overly good resolution: discussed with Win. Basically need to save more than one hit in GEMs.
      - Limit of step sizes: yeah need to revisit this
      - Doug: even if there is just one hit in the GEMs (one electron generated in the active area), it still showers and produces a distribution, and the resolution of that should be of order 120 microns. Nothing to do with sum of the GEMs
         - Cameron: particles come in at a steep angle to the sensitive area
         - Ethan: think this is a question of what we are calling a hit.
         - Shower is not currently simulated. We are not including gas volume, we are just looking at electron itself.
         - Doug: you don’t want to simulate the shower. That’s a hell of a lot of electrons. Instead take the initial ionisation point and add something like a 120 micron spread on the readout layer.
         - Cameron: also we are reducing the density of the material to suggest the holes.
   - Cameron: do we know what step size we want? Doug: half a mm should be fine. Cameron: not currently set manually but should be pretty easy to do
   - Laura: let’s go ahead and add the extra hits in and change the step size
   - Do we want to add noise to the channels? Wait and measure
   - Pedestal and gain values: ?
      - Have we been using GEMs at TRIUMF? Not really; working on trigger and waiting on instructions from Hampton. That said, if we had something we specifically wanted to measure we could do that.
      - Ethan: would be cool to see clusters. Laura: did that a while ago with a pulser, but waiting on real trigger
   - Cameron: what is current process of running Cooker on G4 output file?
      - Laura: don’t have to do anything to the output. Then gemini_digi recipe for the digi step will also output a root file. Then gemini.xml converts that to hits.

TODO Kate:
   - Follow up on David’s reimbursements - not heard even an acknowledgement
   - Follow up with Connor re Ethan

## April 9, 2024

Laura update:
   - Was doing GEM digitisation validation
   - Showed some plots of double peak structure; also resolution looked way too good
      - Win & Jan figured out double peak was from saturation
      - Resolution: nothing seems to be wrong in code, but unclear if it is accurate representation of reality
      - Proposes offline chat?
      - Ethan: how are you determining the reconstruction? Gemini vs straight out of sim. Ethan: tracking resolution is different from hit resolution, and this is hit resolution, so it should maybe actually be this good
      - Doug H: in these plots, resolution is +/- 20 microns, but GEM resolution is more like +/- 125 microns.
      - Pitch width is 400 microns.
      - Ethan: so this just comes from how well you can reconstruct a hit from charge sharing. Doug: I don’t believe it can do this well. 
      - Laura: digitisation spreads charge over six or seven channels. Doug: that’s 2.4 mm. How could it then come out this precise?
      - Ethan: there’s no smearing applied on top. Laura: there’s some random noise: pedestal, common mode. This is showing you can fit a Gaussian to a Gaussian distribution very well. So not surprised it works so well.
      - Laura: we should add smearing at this point, shouldn’t we? Doug: Yes.

Win: G4 multithreading with trigger code?
   - Can’t figure out what is going wrong and why it seems to be platform dependent.
   - Looks like a memory issue
   - Suggestion to try smart pointers to possibly clean this up

Ethan & shielding
   - Needs to implement rim based on info from Doug
   - Waiting on beam parameterisation for next steps
   - Question to Aveen: status of clarifying where beam elements are
      - Stephi has been working on this. Need to get something firm from her. We know.

Doug
   - Transoptr: what computer does it need to run on? Anything is fine.
      - Doug has a student who could possibly work on this over the summer. We think it’s easier to do this at TRIUMF but could be done.
   - Doug met this morning with Richard and Ernie and Joe. Model for beamline that Joe has bears little resemblance to what we think is real. Got model of beamline downstream from scattering chambers and magnets from Chris, and doesn’t think it’s correct.
   - Doug: looks like old extracted beamline. Kate: shouldn’t it be?
   - Need to coordinate this with Thomas and Stephi. 
   - May have stands needed for scattering chamber etc. That would be nice

Bishoy
   - Current resolution code works with visualisation
   - Has an undergrad who can join the project - can they get cedar account? Yes, but we might want to put them under Mike


## April 2, 2024

   - G4 updates
     - Laura was finishing up the GEM digitisation and integrating Cooker
     - Merged yesterday
  - Cameron & resolution studies
      - Slides available - make sure they are posted
      - Window moves things in the right direction, but need to do test with higher density material
      - Confusing results changing transfer matrix.
      - Transfer matrix: take GEM x and y and difference in x and y to the second GEM, and fit to get the minimum difference?
      - Training is on flat random distribution; resolution is on signal. So perhaps it does better when the signal is distributed more broadly?
      - Looking at output from tmafit.py
         - Blue is difference between polynomial fit and data points it’s trying to describe, point by point, which is kind of Gaussian
         - Width of Gaussian is a metric for how good the fit is
         - Orange is a fit to blue; width describes how good it is
         - Original polynomial fit is four values mapping to one value
      - Maybe better thing is to plot the different resolutions that are being fitted, with fits, and we can look at them by eye
   - Some issues with errors being thrown when running current code in multithreaded mode
   - Warning from Ethan: do not upgrade XCode to 15. And older versions not compatible with newest Mac OS.
      - Story says he has done some of this but it’s a mess, yeah 
      - Need a VM?
   - Win update: was coding in non multithreaded compatible way; now moving to multithreading. Should be ready shortly. But might want to fix current errors before merging in her new code
   - Story update: mainly trying to do tasks that seem to compile OK. Did a lot of digging around yesterday and day before trying to make things compatible with 15.3. Had mild success. Gets visualisation working and just gets segfaults at the end.
      - Now just finalising APV cards. 
   - Ethan: FLUKA update
      - Discussion with Rock went well
      - Ethan committed to doing 50 MeV studies also
      - Said DL needs to finalise everything. And once that’s done we schedule a second meeting with Rock and Roxana. Rock would want to see some results and then he’ll give seal of approval and assign someone named Max to help us write safety report.
      - Rock doesn’t think anyone from TRIUMF needs to rerun the code, but this may also be a strategy to avoid committing person power. 
      - Rock says we need to get report in CNSC’s hands by July.
      - Max will help us with stuff like the gas bottle safety, lockout procedure, etc.
      - Concrete hut does not have to go in the FLUKA or the safety report.
      - Proton beamline is considered a low occupancy area. Other side of wall where the 
   - TODO: Absolutely, 100% need to clarify whether or not the area behind the wall is going to be a low occupancy area. Now, vs 5 years from now. When it is a hole in the wall will it be locked out while e-linac is running?
      - Can we ask someone other than Rock about this?
   - Further minimisation of amount of lead we need: don’t really need to shield backwards direction? From our perspective there’s no need to have anything back here.
      - This also depends on whether there’s any occupancy rates in the tunnel.
      - We have no guidance on rates for dipole/quad tolerance
   - Ethan needs beam optics as soon as possible; he can then follow up on this. Documentation we have says this is a low occupancy area

## March 26, 2024
Laura (GEM digitization)
   - Slides on git
   - Merge request submitted for Muse -> DL geometry changes for GEMini in cooker
   - Some updates also made to G4 along the way so EventInfo and RunInfo propagated through to the cooker properly
   - Pedestal values: measured value, will wait until we have physical GEMs
   - Validation plots: double peak structure observed, resolution is also too small (by ~ factor 10), investigating
   - Would still like to try to understand where this is coming from
   - Beam optics: Working on getting diagnostics hammered out for next week

Win (Trigger G4)
   - Ongoing merge request
   - Multithreaded output file not behaving, working on it

Bishoy
   - Planning to move the Geant4 simulation over to the cooker folder after ongoing merge requests are complete
   - Will be pushing some changes to facilitate this, Laura can test


## March 19, 2024

Laura
   - Fixed bizarre cooker issue from last week
   - Trees being output from G4 has cooker-friendly event info etc
   - Was not being written properly, now it is
   - Beam optics: found bug last week but fixing it basically didn’t change anything 
   - TODO: put exact specs of beam pipe on TDR. Diameter is in metric, yes?

Update on beam energies and optics
   - 29 looks bad. Below (down to 27) and above we can get decent tunes though
   - 20, 10 etc are going to be a mess because PMQs way over-bend the low energy beam. We are going to have to figure out a maximum current (probably with FLUKA and using best-case tunes) and get low energy collimator involved.
   - Need to specify some of this stuff in safety report?

Win
   - Working on adding sensitive detectors in simulations

Cameron
   - Had to revert the stl’s because of missing facets in the ones that were on git
   - “Slightly broken”: error messages about incomplete geometry
   - Can we ignore it? Maybe
   - Need to add how to save and reuse random seeds to README

Story
   - No updates today

Bishoy
   - Since G4 is a subdirectory of cooker, should we delete that and keep it as a submodule?
   - Ethan: push everyone into cooker.
   - Move after current changes merged

## March 12, 2024

Miscellaneous G4 stuff
   - Laura put in an MR with her changes. Good to merge?
   - Cooker stuff: event info is not working in simulation in either Muse or DL; Laura will take a stab at fixing that.
   - Win: G4 gives exceptions/errors in 4.11 and not in 4.10 for the current geometry
      - Seems like nothing’s really missing in results, but the warnings are still a bit unnerving
      - Could try taking out small screw holes on the windows?
      - Progress on triggers: working on it. Can see it in Win’s master branch if you want to check it out.

Beam optics
   - Aveen is redoing checklist to make sure things are OK at all energies. Still need to solidify where BPMs and diagnostic elements
      - 29 MeV looking weird
   - Once Aveen is happy with numbers we can put in the orders.

Ethan shielding update
   - Newest idea is to wrap the chamber in around an inch of lead and poly
   - Might need to take out a bit right around the outgoing pipe because of the PMQ
   - Small box still remaining around SiPMs but it’s very simple: 1 cm lead with no roof. Seems enough.
      - Doug: could take off the back wall too, could make cabling easier. 
      - Ethan: maybe you just need an L shaped wall?
   - Very good improvement in rates!!
   - Looks OK for SiPMs too.
   - Running temp in the hall? Not huge. Governed by outdoor temperature. It was probably cold winter temperatures that fried the gun. 
      - In the summer, is the hall cooled? Stephi: normally it’s very stable around 22 degrees. 
   - TODO Ryan: ask Michael if he can buy us new cables that are thinner
   - Aveen to Doug: is field map for spectrometers from November the latest?
      - Yes
   - TODO SBU: put final field map on the server

Bishoy: has a pull request
   - If we want to modify MainzGen going forward we could maybe do it in cooker?
   - Was a git submodule and now it’s just ported into the package.


## March 5, 2024

   - Doug pointing out that taking a random deep chunk out of the PEEK is not allowed because of bowing
   - Win has really nice looking STL files included in Geant
      - Any noticeable slowdown? Win hasn’t noticed much
   - Laura: 
      - finishing up multithreading modification to get digitisation into GEANT
      - Found a bug but doesn’t think it affects anyone
   - Jan: did we ever resolve generator ambiguity?
      - Me: nope
   - Cameron: will push changes to allow running of resolution studies
   - Jan reminds us we should do a paper
   - Story: APVs progress
      - Has them on one spectrometer
      - Need to ask Michael what material to approximate them as
      - Clarification on coordinate system: axis on the left in both, not mirrored around the beamline
      - Bethe-Heitler generator progress? Not yet.
   - Beam optics:
      - Got agreement with target in, no magnets
      - Added magnet back in; seeing disagreements again
      - Ongoing tests since last Tuesday: see slides
      - Ethan asking: how good is convergence?
         - Expect “no target but magnets” to agree.
   - Ethan on shielding
      - We are waiting on news from CNSC
      - Implemented concrete hut in its appropriate location
      - Dose rate in hut is essentially room background type stuff. Very low.
   - Doug: reminder we need to to schedule meeting on coordination.
      - TODO Kate
   - Doug: about to order carbon foils (1 micron and 2 micron); will ship directly to TRIUMF
      - Jan would prefer 100 nm
      - Doug does not think this can be done


## February 27, 2024

Beamline sim
   - Aveen and Laura got it to agree with no magnets, with scattering angle and with and without beamspot
   - Adding one magnet back in doesn’t agree any more. Meeting this afternoon to iron it out.
   - FLUKA plots sent to CNSC contact

Step file situation
   - Win update: had some slides to show
      - Last week, was running into an overlap issue. We had hypothesised it might be the PEEK overlapping with the spectrometer
      - To debug, she turned off everything except the PEEK
      - Still got error, and even when not combining parts. So error when combining or not combining. 
      - That said, combination didn’t include everything. Only possible to combine into two pieces (right hand side and left hand side). And still not possible to combine in screws.
      - Also tried just half of the PEEK (single piece) and then it does not complain.
      - So something interesting where we need it all combined into single pieces in order to be safe against errors.
      - Jan: need to figure out why Fusion doesn’t want to combine these parts
   - Doug: is PEEK the only issue?
      - Win: not clear, just playing with PEEK so far.
      - Doug: originally no screws in the PEEK. Joe: they’re still just pins, not threaded screws.
      - Joe can make a version without holes for Win
      - Longer term, we need to be able to edit this ourselves so we aren’t totally dependent on Joe.

Trigger implementation (Win, Story)
   - Win has initial location estimate down, with triggers in place - still needs to work on verifying all the code to make sure that the output is what we want
   - APV’s (Story)
      - Relative coordinate system is good if you want to center things on the GEM but really annoying if you want to move things around. 
      - Needs to validate coordinates with Cameron. Then it should be smooth sailing from there
      - Ethan: has his code from Mainz to send along that could help. Two special classes (spinor, 4-vector) from Harald that may have some sharing restrictions. Jan says this is fine, Harald is on DarkLight.
         - I also think that we have the code already
         - Ethan will fwd to Story but let’s not GitHub it til we have explicit permission

Bishoy:
   - All generators are working now. 
   - No big update this week though

Laura:
   - Last week, thinking about trying to validate the GEM digitisation. Can either:
      - Option 1: Put the event number and the timestamp and run number and whatnot in the Geant files as integers and then modify Gemini code to take those instead of metadata classes
      - Option 2: if we ultimately want those metadata classes, we could try to add them, but we’ll have to modify output trees
      - Jan: we have to write the metadata classes. No way to avoid that. So then do option 2.
      - Need to access tree with analysis manager. This may require some fussing. Need to follow MUSE example?
      - Move away from AnalysisManager? Overload it? Something for Laura to play with.
      - Coordinating with Win? Can Win push it right now?
   - Longer term: do we want to integrate Geant with cooker?
      - Jan: not sure. Advantages of having it as a standalone program. Question really is whether we want a bunch of slow control stuff in there?
      - MUSE has it separate. Seems like a not bad idea.
      - If you run it as a plugin you have to rip out the G4 event loop and put your own in. You *can* but it’s a bit icky.
      - Conclusion: leave it separate for now, but update the tree to be compatible with having the metadata output.

Cameron:
   - Resolution results: surprisingly good. 120 keV.
      - Why not worse than before? 
      - Jan hypothesises that it’s because the angle is super messed up anyway
      - Tests to do:
         - Try with no window
         - Try with window very dense (e.g. lead)
   - Question from Michael about size of beamspot on GEM
      - Directed toward the collaboration meeting slides from Cameron
   - Jan wants a paper on the sim


## February 20, 2024

Update on beamline sim: Laura at conference, so not much progress at present.
   - Added magnet and it is not agreeing anymore. 
   - TODO: try to make a call. Let’s discuss with T & A on Tuesday.  Kate to send email.

FLUKA
   - Update from Ethan: plots ready to go to CNSC; agreed on it yesterday
   - TODO Kate: send this.
   - Ethan looked over Mike’s papers on dose in the SiPMs. 
      - Mike performed radiation tolerance studies in the past. Appeared quite sensitive. Mike’s old studies were done with pions and muons, but it should be normalised so Ethan thinks the interpretation would still be OK.
      - Mike thinks that because damage is due to dislocation, it could be less bad with electrons
      - Studies from 2007/2008ish.
      - Other studies Ethan saw had quite similar results.
   - Studies were looking at degrading response to individual photons. So we do have some amount of leeway there. Could lose single photon resolution.
      - We don’t need single photon resolution - energy resolution is really broad anyway due to scintillator being thin. So we don’t need very good resolution.
      - Trigger doesn’t have efficiency studies yet. Ben did a small test in December but wasn’t in coincidence or doing actual runs.
   - Muse radiation damage studies documented [here](https://www.sciencedirect.com/science/article/pii/S0168900220311980?via%3Dihub)
   - Can we actually irradiate and test? Issue is not wanting to sacrifice 4 SiPMs for this.
      - We have 10 to 20 spare SiPMs and will end up with around three detectors. Not a ton of spares for this.
   - Are there studies from Muse? They are using same SiPMs …
      - Really low beam current
      - Mike can ask JPARC guys too
   - TODO Kate and Mike: look into whether we can test irradiating a board.

Bethe-Heitler:
   - A1 collaboration wrote an electron-carbon generator for this (see [paper](https://link.springer.com/article/10.1140/epja/s10050-023-01128-y))
   - Ethan got hold of the author
   - Could use it for validation

STL file production: Win?
   - In current step, can output .stl file for any part we want. But it seems like there are too many details for Geant. When we run events, it gives a warning about overlaps. 
   - Trying combining surfaces. Works for some of them but not others. E.g. can combine big pieces of PEEK but not the screws. 
   - Trying to take out screws. Cameron tested file and we’re still having issues with overlap. 
      - Do you know which file it is? Seems to be the PEEK?
   - Win talked to one other Fusion expert at SBU but they were not able to help with this.
   - Jan will take a look.
   - Could be overlap between chamber and PEEK?
      - Win will try making a self-consistent model with new chambers too

Resolution checks with new setup: Cameron working on this but needs more events.
   - Dusted off the cobwebs of the file input code. Works; runs. Used event file that I sent before. 
   - Needs to update some of the G4 model. 
   - Used python file from before
   - Python code which fits transfer matrix: reads tracks from G4 and just fits those. Doesn’t make any assumptions about magnetic field
   - Event weights? Can Cameron check?

Ongoing G4 modifications:
   - Win adding triggers
   - Story adding APV cards
   - Laura will add some of Cooker event metadata structure. 

Bishoy
   - Model: run radgen as part of cooker or standalone. Get root files out of it that we can put into G4 as input parameters. So trying to set up to compile inside Cooker framework. Can do that now.
   - Check README: can run it just the same way we ran it by itself.
   - New pull request
   - For MainzGen, just going to modify CMakeLists for now. 
   - TODO Kate: get MR into MainzGen
   - Students working on pipeline from generators to G4. Make sure we can get the files and run them in G4 etc.
   - TODO Laura: click big green button and accept it. 

## February 13, 2024

GEM digitisation
   - Geometry updated to match our actual setup (wooo)
   - Laura will validate and push soon

Beam optics
   - See slides in Gitlab repo
   - Laura and Aveen actively working on this
   - Disagreement in what scattering RMS seems to be, even with all magnets off, between Transoptr and Geant
       - Aveen thought/question
      - Today: trim RMS and give to Transoptr and compare to trimmed output
   - Will still track highly outlying angles in FLUKA
   - Transoptr is happy with non-Gaussian but not with non-linear
   - Will tinker more today and then add back in the simplified out components (beam spot size, magnets) and track how agreement evolves
   - Happy to proceed if this works

FLUKA
   - We should set up a chat with Ethan about what SiPMs can handle
   - He has nice plots for our guys ready to go; will send them as soon as axis labels look good

STL/Fusion
   - Win working on converting files; they currently have a ton of edges
   - Story having some g4 issues; we should debug with him offline

Bishoy & cooker
   - Want to have generator class as global (topmost include directory in Cooker)
   - Some ongoing issues with getting that working smoothly, though



## February 6, 2024

Beam optics
   - Aveen, Thomas, Laura met last week and ironed out a few issues between Transoptr and G4
   - WIP, still trying to settle on some sort of definition for what gets thrown out of G4 to preserve some agreement between it and Transoptr
   - Should at least agree up to the first magnet

FLUKA
   - Ethan's slides are in the git repo
   - Some interesting results, including some increasing does with shielding thickness. Secondaries?
   - Run for additional shielding thicknesses, more stats, more sensitive detectors for different particles
   - For fluence, no issue with 1000h run, dose more concerning need to understand SIPMs better (manufacturer dependent)
   - Shielding hut location should be finalized. Mike will send along.
   - Also need hard number on the proton shine from the hole in the wall. Should be a paper on TRIUMF servers somewhere.

Detector Simulation
   - Cameron able to get stp file into Fusion, solidworks file posing issues
   - Autodesk license causing some problems for Story, educational license?

Mass Resolution (Cameron)
   - Old code is working, but should make new G4 files
   - Unsure of status of MainzGen to G4 pipeline, will have to ask around

Cooker (Bishoy)
   - Radgen root file not producing in cooker, but fine in standalone. Work continues.

## January 30, 2024

Getting updated STL files
   - Joe wants to talk to Chris to see about how he was providing these
   - Doug will talk to him after this meeting and he’s able to get back in touch

G4Sim/Cameron update
   - Waiting on STL
   - Noticed that when we switched to STL for everything combined, it was a factor 2 slower
      - Cameron was running on the lab computer using 16 threads, and found 100 million events was 8 hours
   - Maybe just ask for separate pieces for the spectrometer arms and the chamber
   - Try with Autodesk Fusion - this would let us make our own STL of whatever we want 
      - https://www.dropbox.com/scl/fo/iuufqqevskmgk00kz6sc2/h?rlkey=7repp8r3kv7f4os79vaiuxzs5&dl=0 
      - Who can do this?
      - Cameron is struggling with fusion license. But you can get a free license. 
      - Let’s see if Cameron can give it a try, and Jan will help him if he gets stuck
   - Plan: Cameron, Story, and Laura will give this a try and we’ll see where we get with it

GEM digitisation 
   - Editing geometry
   - No showstoppers, just more work

Beamline simulation
   - Talked with Aveen last week. Need to update magnetic fields.
   - Meeting this afternoon

Ethan
   - FLUKA updates? 
   - Appropriate geometry in place for shielding. Nothing to show because it’s just boring to look at, but hopes to have detailed comparison with dose rate at SiPMs next week, with variations in the shielding.
   - Will have a table of results next week
   - Figuring out nicer plotting to get us something for Michael T
   - Flying to Switzerland tonight and will be back in a week and a half, but will be online

Bishoy
   - Will have a pipeline in place soon: generator to G4
   - Thanks

Doug
   - G4 course? Doug will forward to the list
   - At JLab.


## January 23, 2024

Cameron just back from vacation. Anything to report on?
   - Needs a week to just get back on track

Laura reporting on beam optics
   - Looking at magnetic field simulation to test 
   - Checks for Kate and Laura to do:
      - Compile and run each others’ code
      - Run Kate’s code with g4 11

Ethan update
   - Nothing to update us on
   - Kate requested that Ethan give us a nice version of plots to show the CNSC rep

Stephi discussion
   - Ran successfully around 32 hours continuous before power bump killed the test.
   - Probably due to the extreme weather
   - Back to new attempt.
   - Will not be in meeting tomorrow because she’ll be on call tonight 

TODO Kate
   - Email Ernie and Arthur, cc Stephi and Doug, to set up power supply discussion


## January 15, 2024
Meeting time: conflicts for some, Laura will send around poll

GEM digitization (Laura)
   - See slides on github
   - Now reconstructing hits
   - GEMs have been updated to DL dimensions but APV configuration is still the MUSE config, working on updating
   - MUSE APVs have only 250 channels for two, DL APVs have full 128 channels each

Vacuum chambers (Doug)
   - Finalized vacuum chamber design
   - 10 cm of peek, window now aligned with trajectories
   - Can possibly add lead shielding for APVs
   - Window ledge is quite close to flange, but around 5mm clearance everywhere 
   - Plenty of peek for elastics on both arms
   - Step files can be sent around
   - Ask Kate about how she wants files transferred for G4 sim + drawings
   - Dropbox?

FLUKA detector shielding (Ethan)
   - See slides on github
   - Borated polyethylene at TRIUMF?: they are funny shapes. Big sheets from wall? Doug has some at Bates that he may be able to ship to us?
   - Lead brick instead of 1 cm thick sheet may help with photons
   - Need to understand the dark current limit better, Mike: 200-300 nA is the dark current we expect out of the box
   - Energy distribution of the gammas? And finer position? could maybe implement thicker shielding in some problem places
   - SiPMs need to be added to FLUKA simulation, currently just looking at integrated dose in shielded box to give upper limit 
   - This shielding eliminates hot spots on the ceiling, so concrete not needed
   - Proton beamline on other side of the wall, need to figure out if this affects us, in particular the electronics hut

## January 8, 2024
Will send an email around to see if there are conflicts with the current meeting time for the new semester.

GEM digitization
   - Laura: fixed one issue related to the gain not being set which caused the APV channel readouts to be enormous. Now fixed, but still no hits. Investigating.

Scattering
   - Thomas and Aveen working on implementing latest setup, checking the full list of energies
   - New RMS scattering from Kate is still a bit too large, but closer

FLUKA
   - Ethan is working on implementing detector shielding to prevent radiation damage. Numbers to be checked with Doug.
   - Hut with no roof + donut
   - Borated polyethylene + lead
   - Unsure what the "damage" reported by FLUKA from the 1 MeV equivalence scoring is, no units. Ethan will ask FLUKA expert and send around paper.

Detector model
   - Doug: Joe Dodge has taken over the design of the magnet chambers from Chris, has made some small changes. GEM position may change slightly.
   - Joe will send around new files once design is stable

## December 18, 2023

For weekly meeting, do we want one this week?
No - MIT can just proceed.
Skip meeting on Wednesday and meet next on Jan 10th

Update on scattering
   - Aveen thinks this looks sensible
   - Plan to see where we’re at next time we meet

GEM digitisation
   - Laura hitting issues: 
      - seems like digitisation is working, outputting what looks good.
      - Subsequent reconstruction with gemini is not outputting anything.
      - VSCO (?) isn’t working well with darklight - expecting something it isn’t getting, tracking it down
   - Should we be using code from ELFIN?
   - Only thing different is number of channels. So there may be assumptions about squareness that we would have to loosen.
   - Manju using cooker from ELF
   - Ethan: be guided by ELF version of the code

Any GEM progress at Hampton/JLAB?
   - Have Ar/CO2 bottles set up in the lab and should be able to get the source today. 
   - Trying to play with a delay generator 
   - Thinks they can do something before the end of the week
   - Discussion re looking at the four bad gems. Michael ok with doing it but not sure Manju should do it alone. Ryan is at PSI. So it’ll have to wait til first week of January.

Question about nitrogen versus not:
   - Doug says you can just flow nitrogen for a day or so, no need to really leave them on nitrogen all the time
   - Manju has theirs on N2
   - Michael told us to keep them on nitrogen
   - So we don’t think we have to but we will do what he says

## December 11, 2023

Entirely devoted to talking about beamline optics and Geant vs Transoptr. Slides in git.

## December 4, 2023

Bureaucracy
   - Set up Laura and Ethan as extra co-hosts and run test on the meeting room
   - Git for keeping materials
   - Laura to take over from January

Beam optics
   - Beam optics note expected this week
   - Aveen to test 10, 20, 32 in addition to 30. This is for Moller scattering.
      - Ethan testing 31, 32 in comparison
      - Get Aveen to try 31 and 32 if we really identical comparisons
   - TODO Kate: get multiple scattering distribution of particles to Aveen for lower energies

Geant4 development
   - Practicality: good? Seems to be. 
   - Idea is that simulation is a plugin called by cooker
   - Eventually moving simulation package into Cooker. This means that it will be able to see header files for custom classes that way. So probably not worth hacking away at it now.
   - Get large amount of storage on CEDAR? Maybe.

Cameron working on resolution studies
   - Transfer function fitting program: goes from focal plane back and forth to target coordinates 
   - Two separate files for the two directions
      - One takes field as input to calculate transfer matrix
      - The other takes the transfer matrix and works backwards to target coordinates
   - TODO: need to check the input assumptions, transfer matrix, etc


## November 27, 2023

Discuss overlap between Laura’s modifications to actions file and possible Cameron trigger work
   - Open pull request

   - If we run what is in master right now, we get:
      - Old vacuum chambers, including old aluminum window
      - New PEEK
      - Controllable angles.
   - Additional stuff we have from Chris is:
      - Single piece from Chris with spectrometers, target chamber, everything stuck together
      - When using that, takes twice as long to run
      - Exit window is different in this one.
      - To run with this, we’ll need to upload the new one and modify detector construction. Cameron has this in his arm
   - For running and saving random seeds:
      - /run/setSaveSeeds true —> saves seeds to files
      - /gun/setSeeds filename

Establish a working mode for this
   - Talking about regular merging into branches

Ongoing work
   - Cameron is working on resolution for momentum and angles
   - He’s working in the text outputs -> do not delete!

TODO list
   - Investigate step size in GEMs 
      - Should turn it down to order 400 microns
   - Still need to implement scintillators
   - Laura will split up the actions file
      - Cameron to check if there are things he should push to it first. Then we’ll do it

Discuss documentation system
   - Let’s try the wiki instead

## November 6, 2023

   - Chamber will be somewhat modified from last version but not done yet
   - Doug will email us the x and y location of centre of the nominal gem tracks
   - ANSWER: 833 mm in x (distance horizontally from target) and 442 mm in y (vertical distance from target) is where nominal momentum tracks should hit
   - For the collaboration meeting:
      - What do you want to see for scattering results?
      - If Chris sends everyone the stl’s tomorrow, can we get results with those?
      - Cameron says yes, 10 hours to run high stats so we just need the results from the stl
   - New magnetic field file?
      - Caveat: met with Jim, Ernie, and Chris and Ernie said current turn number is 11500. Told Xiaxing and she generated the field files and now Ernie might have changed his mind. Won’t change the field much - it’s the iron that defines the magnetic field. All this means is that the scaling to get the nominal things in the nominal place changes. [Moving back to the smaller flange]
      - Scaling for the new field: 1.1/33 versus 30? No real reason
   - To be aware of: size of events on the GEMs is quite small. 
      - Next steps for after collaboration meeting: Plot out rectangle on the GEMs where we can expect hits from particles in acceptance, and cut anything outside of that.
   - Cameron: field binary file was hosted by someone on dropbox, do that again?
      - TODO Jan: put binary file on his server so we can get it from there
   - Ethan & Aveen:
      - Aveen has a small update. 
      - Got measured field gradient in PMQ, and it’s different from how they were modelling it.
      - Flatter top, steeper rise and fall.
   - TODO Kate: reach out to Sabr.
   - Bishoy: GEMs. Going to strip the MUSE code and put everything GEM related (GEMINI) into DarkLight. But we also need some of the other GEM stuff? 
   - Skip next week’s meeting.


## October 30, 2023

Update on vacuum chamber/Update on scattering studies - designs from Chris?
   - 20 microns or 10 microns exit window (aluminum)
   - Ask Cameron to rerun studies with new design, keeping peek as standard for now
   - Look at stuff outside of real +/- 20% and see what happens.

Update on optics
   - Aveen update: looks actually good
   - FLUKA matches better than ever and looks better than ever
   - TODO Kate: follow up with magnet company
      - Can we do a 1 T magnet with the larger radius restriction
         - If no, how much longer do we need it to be?
      - How strong is the strongest we can make a magnet the same size as the one we have now?
      - Are these strengths OK
   - TODO Kate check with Cameron re meeting timing

GEMs digitisation code
   - Update Olympus repo from current repo
   - Can look through that. Gemini plugin.
      - Bishoy can help Laura to work on this, and show us how Cooker works
      - Bishoy has actually run cooker on Cedar too
   - Jan will make a new MUSE repo on DarkLight and push current Muse code there. We can steal code from that. - DONE

Discussion re collaboration meeting:
   - Cameron’s update:
      - Elastic scattering rates with new design
      - Scattering due to material layers (windows, gems)
   - Throw in results from Julia R?
   - Look at rates from neighbouring momenta scattering off chamber bits near GEMs (+/- 50%) [Story?]
   - Doug would like a plot with a bump with a bump on it. [Story?]

Anything non obvious we should be talking about?
   - Doug: Ethan giving Mexico City talk, who wants to go to Lake Louise?
      - Sounds like probably Jan or Laura 

People to assign stuff to:
   - Not Jared, he’s doing TPEX
   - Story has some experience - let’s see if he can do this?


## October 23, 2023

   - Laura and Aveen
      - Output beam parameterization from Geant4
      - Geant4 and FLUKA look consistent
      - Transoptr does a hard edge for field extent, Aveen has a fix but it is not implemented in the rest of the beam profiles in Geant4 or FLUKA
      - Aveen is on work trip right now
      - Slight differences between Geant4 and FLUKA, but not sure if this is due to different transoptr parameterizations
   - Kate
      - Safety report
         - TRIUMF is thinking about it but no official comment just yet
         - Higher energy with target out
         - Lower energy with target in
         - Two separate documents
         - This is an addendum to previous SAR, rather than new report
         - Minimizes writing
         - TRIUMF group will do all the writing
   - Jan
      - Maximum and minimum currents?
      - Low energy collimator exists and is installed
         - Not useable because it conflicts with diagnostics
         - Not designed for e-linac
         - Chunk of metal with holes drilled in it
         - Need some approval to put it in the beam line
         - Maybe Doug Preddy?
      - Unclear what energies are achievable
      - How many target slots will we have?
         - Currently 3 slots: 1 micron Ta, 0.5 micron Ta, Beryllium Oxide screen
         - Maybe we redesign with 4 slots?
         - Depends on how controllable beam current is
   - Cameron
      - Switched X and Y coordinates to be in dispersive frame, but -X is near higher momentum, should be switched
      - Showing low energy hits in GEMs
      - Some questions regarding size of GEMs and chamber exit window, need an updated stl from Chris
      - Shows track that is nominally at central momentum and angle
      - Looks quite off center line 
      - Doug will track down updated drawings from Chris
      - Check after the meeting showed aluminum window definitely responsible for most of scattering

## October 16, 2023

Cameron/scattering studies
   - New STL files from Chris - look good? Yeah seem fine, no PEEK variations though
   - Validation issues from last week:
   - Should offset between bottom and top GEMs be such that dy = 0?
      - We should ask Michael how offset was chosen.
   - Coordinate system? Decision: swap x and y.
   - TODO Kate: get these slides from Cameron
   - E field scaling: thought it should be 36.14, Cameron found closer to 34.3. So instead of changing scaling to make them the same, change position to make them the same. Or both. 
   - Doug: you cannot shift the GEMs up or down along their long axis, bc of physical constraints.
   - Jan’s plan:
      - Put the GEM as best we can according to the CAD model
      - At what scaling gives the same coordinate for e-/e+? Not zero but the same. Scale to 10 different momenta and send in 10 different momenta and check that they end up in the same spot.
   - Is Doug’s number energy, kinetic energy, or momentum?
      - Scaling is defined to allow +/- 20% of the nominal momentum through the vacuum chamber.
      - Showing his trajectories plot. Chris defined vacuum chamber based on trajectories
      - Cameron has a diagram of where the midpoint should be: 0.852 m away from the target
      - Doug used momentum to give us his number. So that is for momentum. 
   - Jan suggests: define all particles by momentum and mass. Agreed.
   - On counting secondary hits: 
      - TODO: Cameron will look at dx dy between all of the hits, event by event, to see how many are close together enough that they would be merged. Use 0.4 mm?
   - On scattering studies: 
      - Want to be matching beam energy which is 30 MeV kinetic.
      - For validation when we’re checking the nominal momenta we use momentum, and for scattering studies we use energy. 

Decision on SAR plots
   - Pinged Oliver and Jon
   - Decided to wait til Wednesday

GEANT result of discussion with Aveen
   - Got some debugging code, Laura is making progress


## October 2, 2023

Discuss scattering results with PEEK
   - Question from Jan: energy and timing distribution of particles on e+ side.
      - Answer: energy known; what is the timing question? Then it can be added
   - Question from Doug H: was the rotation fixed? A: yes
      - He put things back where they should be. Could be off by a few mm here. Cameron has the distance right.
   - Question from me: how does Doug want us to proceed?
      - We can get STL file from Chris
   - Next steps on the PEEK tests:
      - Chris is not overly busy right now
      - Could ask him for some help.
      - Doug will talk to him. Yay
   - Next step for Cameron: 
      - Investigate pathology of e+ side trajectories 

FLUKA/beam shape stuff:
   - Ethan: issue seems to be transoptr handles overlapping magnetic fields
   - Aveen fixed strengths of quads, then separated them, as a test: showed that agreement improves a lot as magnets are farther apart. Looks like FLUKA is the more correct of the two, so we can proceed with using it for license tests.
   - Ethan will follow up with Aveen and see how things are going. Can try to add some transoptr to that.
   - Laura: will follow up with Aveen this week to talk about things and see how things could converge better
      - Beam shape from Aveen, but will confirm later in the week
      - Bishoy suggested tracking via step sizes instead
   - Ethan describing flowchart:
      - Magnetic field isn’t coming from transoptr. Transoptr optimises strengths and locations of magnets. But some other code actually does the fields. Fields aren’t coming out of transoptr but out of the other code. 
      - G4 should therefore match fluka not transoptr


## September 25, 2023

Cameron/GEMs:
   - Things mostly worked out in the end. Slight issue where the origin point was not in the same spot. Needed to measure the diagrams to move the point. 
   - 500 mm back from target but now in the bottom left corner. 
   - Validation run to check that it was still in the middle: x is all good. Y is offset. TODO validation checks:
      - What is y coordinate system defined as for GEMS?  Can we define it to have 0 at the centre? Michael also suggests swapping y for x
      - +/- 1.5 degrees not 2 degrees
      - Where did the 12% we are missing go? How many hit the foil? 

Preliminary background results: PEEK reduced background by around a factor 10.
   - Have to run more to see positrons. 1 in 100k, 211 on electron side. 
   - Why are there still 211? Next step is look at some events. It could be an alignment issue with the model. Might be identifiable by eye. 

   - Hampton and TRIUMF will be helping each other with code management and decoding/digitisation
   - Discussing dead card: Michael says we need JVME code from JLab. There’s a bootable image somewhere, get it from Michael. Have other controllers with existing compact flashes that are running, so could clone those
      - Can also ship it back to Michael if we have to. But prefer to have him send a new one. 
      - Can we go bigger? Not sure. Linux distribution is old. Has not been further maintained and developed. Better not to migrate away from the architecture much. KO has a whole box of them. But need whole JVME unix version. 

## September 18, 2023

Jared: will eventually join DarkLight, not sure in which capacity. For now, taking a gap year and doing research. Will be doing EM Cal for TPEX/EIC. Doing some analysis on test beam data.

FLUKA
   - Met last week for several hours. Still really unclear why there is disagreement between TransOptr and FLUKA. Seems like some of the magnetic fields are not quite set right. 
   - Stephanie working with Rick on this
   - How do we know when it’s actually right? Question for Aveen. But we are agreed that it looked really good with three and now it doesn’t.
   - Aveen did comment on “we now have the fields overlapping” - possibly TransOptr not simulating that right.
   - Laura will provide third point of input with Geant4
   - Ethan: we know things were working with 3-quad setup. Is it worth just running simulations with that for the license?
      - Stephanie: license should lay down what we install and we go from there. But the ultimate call is from RPG and the tiger team. 
      - Already talking with RPG tomorrow about how we might want to actually phrase the license. But can double check with them. 
   - Can you debug by adjusting individual magnet strengths down to zero? Maybe
   - TODO: confirm with company that they could build new quads at the same sizes.

Simulation: Cameron
   - Working? Yes. Great!
   - TODO: send STL files to Cameron

Cooker
   - Things looking OK so far

Story status
   - Coursework is a priority, as are exams.
   - But if he feels he has time, he could work on the cross sections for Moller and Bethe-Heitler, with some assistance from Ethan
     - Ethan has old code from Charles. Was going to work on Moller
     - So maybe work on Bethe-Heitler, which is in existing code (radgen). Just bremsstrahlung so it’s basically our dominant background.
     - Angles fixed, but can vary magnetic fields to see what peak you get? 
     - Classic Bethe-Heitler is ISR photon from the e-. Normally only makes sense if you measure the proton as well so you know the recoil system. So what can you do if you can’t do that? 
     - Bethe-Heitler should have an analytic equation for the cross section (Jan: it’s implemented in code). Go find it and see from looking at it whether there’s a good way to measure it. Plot distribution of e- and photon as function of momentum, see what we’re losing in recoil system.
   - Agreed? 
   - Jan: does X17 come out of the target before decaying? Would improve our resolution a bit while having an acceptance effect.
   - TODO someone: calculate lifetime and travel distance for X17. What fraction of the time does it come out of target?

## September 6, 2023

New schedule
   - Make sure Story has filled it in before making a decision
   - Mike is filling it in now
   - Looks as though 1 pm Eastern on Monday works for everyone

Ethan
   - FLUKA finalisation. Now using biasing.
   - When this is done we will do 

Cameron tasks:
   - Available time for DarkLight. 5 or 6 hours a week? 
   - Test scattering rates in full sim with PEEK?
   - Add triggers to GEANT? Cameron says yes

Laura tasks:
   - Learn GEANT via writing something for Ethan and Aveen’s paper
   - Later, come back and clean up this package so it makes sense.

Ben tasks:
   - Learn software for trigger DAQ
   - Simulation studies?

Sid and Sarah
   - Debug limit setting code and clean it up

Ryan
   - Spoke with Michael about tasks. Will be primarily working with the GEMs
   - Manju? 

GEMs simulation:
   - Doug: two levels of simulation. One: pass particle through GEM, then smear with what we believe to be the resolution. Good starting point, but not realistic.
   - Two, simulating the actual GEM operation. Ionisation, propagation of ions, etc. 
   - What is done now? Jan: don’t simulate gas transport, rather approximate gas transport. But then simulate hits on strips. 
   - Mike: we should do that as much as possible.
   - Can we follow the same software? Should do.
   - Doug: when particle passes through at an angle, the shower is elongated. We should handle this in the reconstruction. Different level of effect for us versus MUSE so we will have to build in treatment. Jan thinks this will be not too hard to simulate.

Trigger simulation:
   - MUSE has scintillators similar to triggers. Ethan will send code to Cameron and I

FLUKA
   - Lowered transport cutoffs for e- and e+, gammas. Lowered to 10 keV and 5 keV respectively
   - Ricardo said better to simulate dose passing through ceiling than to use the attenuation rates
   - Added biasing for ceiling and wall.
   - Long story short is that the ceiling looks thick enough, but maybe for a safety margin we could still add some concrete. Probably doesn’t need to be as much as we had previously discussed. Detailed simulation indicates the majority of the dose doesn’t translate through the concrete. To err on the side of safety just put more on top.
   - Luca and Ricardo both think this is the same order of magnitude as they would expect from previous studies. Looks cross checked. 
   - Should run significantly more events - won’t change the story but will say we should put some concrete on top
   - These are medium strength quads with water cooling so they should survive
   - Trying to debug why shifting field made focusing look different
   - TODO: Aveen and Ethan debug this
   - Do a half cylinder approximation of scattering chamber so we have a reasonably good estimate of how thick the shielding box is

Strategy discussion for SAR:
   - What needs to be in the model? Primary beamline components; spectrometer yokes?
      - Ethan: thinks yokes create radiation that are dangerous for detector, but not for people.
   - Add plots with the extra 20 or 30 cm of concrete to show nothing comes through
   - Do high stats for this one (but no point until agreement in focusing is debugged)
   - Let’s get a draft to Brad and see what he thinks
   - What needs to be in here:
      - Decent model of spectrometer magnets
      - Some extra concrete on roof
      - Understood optics model
      - Need plot versions with target in and target out.
   - Get it into a draft and get it to Brad. Let’s aim for the end of the month.

Note after the meeting from Stephi: consider (?) doing this for 40 MeV not 30. She and Thomas are discussing. Gives us flexibility to do what we want in practice. Optics would not change, though: we design for 30 MeV. So then revised order and version of what we would want to do is:
   - Decent (not perfect) model of spectrometer magnets
   - Understand optics model and get agreement
   - Add extra concrete on roof - let’s do 1 m if we think we can get away with the engineering. No need to skimp. This would mean that:
   - Test radiation at 30, 40 (35?) MeV beam energy. Do humans survive in all cases?
   - Make target in and target out plots at selected beam energy.
   - Request license capping out at that energy!

## August 30, 2023

GEMs stability:
   - Current ranged by around 0.3 microamps. Normal?
   - Doug not worried.
   - How quickly are we bubbling it? 1/s.
      - Would last four to six weeks at this rate.
      - What do you usually do? Doug says reduce flow rate, if you can do it reliably. Trouble with Vancouver is changes in air pressure. 
      - Advice: turn it off and seal them up. But then it’s 24 hours before we use them again.
      - But then we wouldn’t have to flush with N, just go straight to ArCO2

FLUKA
   - Slides from Ethan (see [here](https://github.com/DarkLight-EXP/wiki/blob/main/presentations/Simulation%20meetings/FLUKA_Update.pdf))
      - Questions: can we see the plot? Can we see visually that gammas are coming from chamber?
         - Overall plot is here: 

![](https://github.com/DarkLight-EXP/wiki/blob/main/presentations/Simulation%20meetings/whole_room_6sigma.png)

   - Can we build a chevron brick wall around the chamber? Maybe but not much space
   - Comparison between FLUKA and TransOptr: looks strange!

<img src="https://github.com/DarkLight-EXP/wiki/blob/main/presentations/Simulation%20meetings/fluka_3.7sigmasolution.png" width="45%">

<img src="https://github.com/DarkLight-EXP/wiki/blob/main/presentations/Simulation%20meetings/fluka_6sigmasolution_issues.png"  width="45%">


   - Summation of fields may not be handled perfectly by TransOptr?
   - Aveen talked with Rick about it. He thinks it wouldn’t be too complicated to check integration in TransOptr to validate FLUKA input …. A few other ideas before being sure, but it does look in current focusing like we have majority of e- hitting the edge right at the target chamber rather than downstream from PMQ 1 
      - Side note that this poses potential issues for our detectors as the shielding around them really can’t be that thick
   - What’s the z axis compared to before?
      - Ethan and Aveen will check z axis to get a comparison between old and new optics model and see how we’re doing

TODOs:
- Aveen will cross check model to try to understand field summing
- Kate will get Ethan those safety docs, let’s see if they let us scale concrete to 30 MeV
- Ethan is going to talk to Ricardo, K + E + S are going to talk to Brad
- Ethan will make some plots with z axes for cross checking
- Stephi finds out what’s in the concrete from Doug/other
- [IN PROGRESS] Kate and Stephi and Doug track down whether we can put concrete on top of the e-hall. Some removable blocks?

## August 23, 2023

Summary from last week’s meeting
   - Lots of background in the hall; noting size of the beam is too large.

FLUKA/beamline status
   - Aveen has an improved solution that looks really nice.
   - Previously had 3.7 sigma line at edge of beam pipe. 
   - Current best version has 6 sigma line inside beam pipe. 
   - Would require two new permanent quads, roughly 3 times the strength
   - Changes to be done:
      - Space for clamps in between magnets? Let’s assume 1.5 cm per clamp
      - Validate distance to first edge of first permanent quad from target
      - Let pairs of quads be 3 cm apart at narrowest; does it work?
   - Cross checks that need to be done before finalising any design:
      - [DONE, YES] Location of proposed permanent quads relative to original proposal: do these fit around our spectrometers?
      - [Thomas and Stephi] Enough space for steerers and diagnostics?
      - [Ethan] FLUKA confirms this actually gives us satisfactory radiation?
      - [Aveen] Check if model works without the target in
   - Questions for company
      - Is it safe/practical to put these within a few cm of each other? Will they try to twist/attract/repel each other very strongly if they are 3 cm apart?
      - Can we get a full field map for these?
      - Quote for three new ones with different strengths? Can they be made with the same outer diameter as the earlier ones?

Other FLUKA studies:
   - Neutrons inside shielded zone? Ethan is checking. Weird results. Digging is required.

Geant4 status - need detailed studies of PEEK design, still. Have usable inputs from Julia. Anyone have time this week? Pretty easy!
   - Kate can try to do this if she gets time.



## August 2, 2023

Story
   - Take on Bethe-Heitler cross sections calculations

Julia
   - Is working on trigger stuff
   - Will look at Doug’s models of the chamber modification around Science Week

Geant4 code side
   - Going on vacation for two weeks
   - Hand this over to Laura when she starts

Generators side:
   - With Sid: understanding exclusion plots for generator studies
   - TODO: Still need to understand e+ vs e-
   - TODO: Look up Madgraph version for PRad - MG5?
   - Sarah will do rest of her studies as honours project

FLUKA side:
   - TODO Send documents to Ethan

Ethan:
   - Moller calculation

TODO Thomas: needs to come up with list of magnet specs.
   - Magnets that have a BR = 50 MeV/c momentum (30?)
   - Stephi to ask Berlin ERL?
   - Ask Cornell


## July 12, 2023

Doug's scattering studies
   - Did you get hold of Richard? Can we have a strategy meeting with him and OK?
      - Richard was going to talk to Oliver this morning. Doug hasn’t heard from him since. We’ll see what happens.
      - TODO Kate & Mike: have a TRIUMF/UBC chat with Oliver, leaving Richard out of it, and then come back to you guys
   - Update on scattering
      - Doug’s toy studies give very different results from Cameron’s. On the electron arm I think that the difference can be accounted for by dropping the input particle range to +/- 1.5. TODO Kate: test this. On the positron arm there is no clear reason for the discrepancy.
      - Doug found that 9/16ths of carbon cut rates by around 4. He found a window is by far the best (but obviously the most technically challenging). Factor 4, if correct, is not that significant for us. Doug will talk to Jim about the window.
      - Jan requested that we see the impact of multiple events to see what is going on in the positron side of Doug’s simulation
      - TODO Kate: figure out visualisation of interesting events in Cameron’s code
      - TODO Doug: send code and slides to Jan and Kate

FLUKA stuff
   - Discuss power on collimator in nominal tune
      - Plot shows energy deposited in GeV per cubic cm per primary: each bin entry is energy density.
      - Integrate, multiply by beam current, and you get power.
      - Sanity check: integral is 0.0299, so there is 30 MeV of energy deposited in the geometry per electron. 
      - Found change of several orders of magnitude going from 30 MeV to 50 MeV
   - Tune dependent and probably foil dependent.
   - Variations we should test:
      - Thicker foil (2 microns)
      - Beam displaced by 1 (2) mm in x
      - Beam displaced by 1 (2) mm in y
   - Show full image of dump and collimator with dose: majority is inside the dump, so small numbers are plausible
   - TODO Kate and Stefi: list of SAR plots for discussion once the collimator is wrapped up.

Background measurements
   - Show plots, talk about conclusions
   - Ethan: FLUKA resamples events that end up in outlying places, but this could still be a statistics issue. 
      - Running larger amounts is a pain for storage though. 
      - Do we care?
      - SAR didn’t care. Put in 1B primaries and essentially they see nothing comes out, so they’re happy.
      - Jan wants one run with big statistics to confirm. After that, if we see this is the case, go back to just using dosimeters as the final word and take that.
      - 250 Gb freed up by removing some old stuff
      - TODO Ethan: make binning coarser to save space - for what we are doing we won’t need this level of granularity - and do a higher stats run.

## July 5, 2023

Background measurements
   - Get Ethan’s FLUKA results and redo comparison
   - Get measurement of locations for the dosimeters now

Julia on random background shapes
   - Jan says that at 17 @ 45 he didn’t see this
   - So we will check there and see how it looks. Next step.

Jan’s poster from the poster session.
   - Right now, making A’ as initial state radiation from electron
   - Could also do it from neutron excited state decaying to ground state via radiating A’
   - Do it with photon beam instead of electron beam
   - Tag neutron by detecting bystander proton. Kinematically constrain, reducing 
   - If we could kill combinatoric background we could get 17 at 30
   - Explore this? If we don’t tag neutron but just use gamma beam, what would we see?
      - They have deuteron target, tagging neutron with proton. 
   - Mike: before doing any work on this we’d have to see if it’s possible to run this in our hall. Sounds very complicated.


## June 27, 2023

Talking about SAR:
   - Want to go up to 40 with this license?
      - Then need to have our current version (30 MeV, 330 μA) and the “maximum energy” (40 MeV, 250 μA) -> both = 10 kW
      - How much shielding do we have to add? What would just a wedge of lead around this do, and how thick would it have to be to keep both of those at the safe line?

FLUKA
   - Ethan can take a look at the above
   - Will look at shielding

Discussed hits results

Ethan will submit abstract to DNP on Moller scattering - will circulate it soon


## June 21, 2023

Doug simulation updates on scattering
   - Showed something at main meeting yesterday
   - Got a simulation of the back side of the vacuum chamber and simulated GEM detector and made it active.
   - Jan said it didn’t look as bad as what Cameron had shown but that needs to be studied further
   - No field and electrons at fixed angle
   - Looked at 50 or 60 events and saw zero - but that’s not that different
   - Talked to Jim. He understands the problem. Came up with a solution: weld a tab at the convenient point to be inside the vacuum chamber so we can add say 5 mm of graphite
   - Jan: we should use stl to make simple insert that isn’t perfectly aligned with wall and drop it in. Just need to make this in CAD program and put it in. Jan has Autodesk Fusion  and Fusion is easy to use. Probably have room for 5 mm thick thing.

Ethan discussion: remind me, factor 10 reduction from half micron foil puts us at what background levels relative to goal?
Linear dependence on current?
   - Muse issues are muse issues

Cameron - screenshare and show us what you’re doing?  They look really good
   - Retry with +/- 1.5 degrees to mimic collimator?
   - Try to make new part with Fusion that can go inside and be absorber
   - Down to 2524 hits in gems (versus 3000 before) for 100000 particles
      - Discarded 332 hits due to having more than one particle
      - Believe this is the bulk of the 2524 hits
   - 4/100000 on the positron side
   - This only takes a minute on Cameron’s side
   - Let’s do higher statistics 

Welcome Sid
   - Simulation now
   - Eventually, statistical analysis?
   - Sid is not physics department, he is applied math

Sarah/Story/Julia: bye Sarah, and thank you!

TODO Kate: send letters of invitation to Doug and Ethan and set up visitor status/training

Doug sent APV chips to Michael (yay!)

## June 7, 2023
Bishoy
   - How many people tried using resolution code inside Cooker? Has anyone tried it?
      - Me: not sure how to run so I did not. 
   - Bishoy will give tutorial with share screen
      - All executables, plus the symlinks to the sty/field/mac files, end up in build
   - K added current field file in Dropbox and Cameron will test if it is scrape-able

Ethan
   - Thickness of concrete blocks, and the thickness of the pipe: Stephanie says that they vary actually, and that Doug will be able to confirm. He’s on vacation til next week, we ask him then. TODO K&S: contact Doug P next week
   - Concrete hut location: depends on GEMs cabling tests. From Stephi’s side it doesn’t matter, since it’s not about the shielding, so we just solve it for ourselves
   - TODO Kate: tell Doug to measure cable attenuation of signals and tell us how long we can go.
   - TODO Stephanie: find out about the actual requirements in beam hall roof.
      - Stephi says we could stack some more concrete on top of the roof but we’d have to unstack it every time we have to use the hatch.

Scattering
   - Cameron TODO: Make a virtual detector on the yoke and on the vacuum chamber wall 
   - TODO Kate: Send slides to Doug and Jan
   - Jan wondered if we should reconsider second order effects like kicking protons out of things
   - Ethan reminds us that we could consider titanium or aluminum
   - TODO K&S next week: go find existing collimator and understand what it can do. Email Thomas?
   - TODO all of us: examine impacts of changing current and/or changing foil material on everything

## May 24, 2023

Collaboration meeting
   - Confirmed talk materials with Story and Cameron 
   - Cameron could use old model with boxes as sensitive detectors and get some scattering studies that way too

Getting graphics working in Geant on WSL
   - What operating system? Windows 11. Just WSL with no separate window manager.
   - Ross sends a link that may not be necessary with Windows 11, but does the Windows side server for WSL https://mobaxterm.mobatek.net/

FLUKA discussion
   - Explanation of the distances
   - Ethan to tell Stephanie exactly what needs to be measured
   - Ethan’s dump: 150 cm. Grey part goes from zero to 150. Then 150 to 263.5 is shielding. So Aveen has around 15 cm more in shielding. We should figure out what is reality there.
   - How FLUKA was handling transport wasn’t quite appropriate. Fixed multiple scattering.
   - Aveen’s instinct on the current status: saw this kind of shape before when trying to optimise spacing, so it could well be that a distance is still a bit off. Not super concerned.
   - Down to the point of worrying about cm level effects.
   - Can start making human safety dose plots and drop in concrete shielding
   - Looks good towards collaboration meeting

TODO us:
   - Go downstairs and measure:
      - Position of everything along the beamline, from shielding out to dipole. We are double checking the schematic. Basically we are validating schematic. Nothing upstream of the dipole matters.
   - Kate: send phone number to Doug

## May 17, 2023

FLUKA:
   - Cross checks?
      - One of these is the beam envelope, see question below
      - In progress: Ethan is working on fixing random number seed bug
   - Collimator power?
      - For collaboration meeting? Yes!
      - Extract the value for the 2 and the 5 or 10 micron foil as well, for some safety margins
   - List of plots needed for SAR
      - Stephi is putting this together
   - Proposed shielding layout - draw little picture
      - Test 1 foot, 2 foot, 3 feet (?) concrete walls
      - 7 feet tall
      - TODO Kate: send something clearer than this lol
   - Beam envelope?
      - No way to generate a curve, but could have some output detector or plot on the beamline region showing the trajectory of every particle
      - Ethan will do it, ideally this week, and then Aveen can show that in her talk


Collaboration meeting:
   - What should the students show?
   - Cameron: update on scattering studies with current geometry and fixed material interactions? Hit distributions? What plots are available?
      - Just a report on the status of the simulation. Show some screenshots of the detector and the setup.
   - Story: nothing new, but clearer summary of previous work leading to angle fixing?
      - Yeah, show why angles are where they are. Discuss in context of GEM rates. Can also then verbally say what he’s been working on for GEANT.
   - Shorten Story’s talk and add talk on software for GEM reconstruction?
      - Yes, add talk from Bishoy on Cooker integration
   - Add Moller talk at end of day
      - Mention the possibility of looking at Moller scattering at a range of energies - describe proposal here?
          - Look for peaks in e- energy/momentum distribution 
          - Focal plane set up for looking at elastic Ta peak would be around 31 mev.
          - Should also be a peak from elastic Moller scattering (two actually, there are cross terms) in addition to peak for scattering off of tantalum nuclei. 
          - There will be plenty of Moller scattering because there are lots of electrons in Ta.
      - Measure size of peak 
      - There are analytical calculations of Moller scattering to compare to, but there are also radiative corrections with not ignoring mass of e-
      - Follow up on measurements in the literature now. What is actually new? How much beam time do we need to get something
      - Doug will give this talk! Thanks Doug.

## May 10, 2023

TRIUMF non-software.
   - TODO Kate: talk to Peter and Nicolas. Peter is downstairs across from the scintillator shop. Question is tests of current boards and whether he’s given it to KO and Nicolas. 
   - TODO Make arrangements with KO to talk to Nicolas and get things set up next week.

G4 code:
   - Cameron got spectrometers in the correct places and correct distance from the target
      - Positron arm at 20 degrees on right hand side, electron at 36 on left hand side
   - Put GEMs in but has location question
      - Should put 15 mm between the GEMs, with bottom one at the focal plane
   - As code is currently set up, sensitive detectors are being made out of FR4
      - In real life, sensitive area is gas. But we need a model of the real deal.
   - TODO Doug: send Cameron a list of materials and locations to use in the GEM modelling (based on averaging kapton foils and holes, for example)
   - TODO Cameron: make a detailed model of the GEMS, based on the details in the TDR
   - Ethan: has GEMs in G4 in MUSE. 
   - TODO Ethan: send this to Cameron and Doug, and they’ll all take a look at it. Has 1.7 g/cm^3 
   - Between the cathode and the first GEM is the sensitive volume. So put the sensitive detector that gives us hit x and y in between the drift cathode and the GEM foils (first big gas gap on the way in for the electron)
   - Keep it at 25 x 40 cms
   - TODO Cameron: make a pull request with version with everything in the right spots

Task for Julia: implement the trigger scintillators 
   - Need to determine height, add tracking

Story and the G4 stuff:
   - TODO Kate: get G4 code working with either Geant installation. Figure out what is up with environment variable so we have a consistent way to get this working.
   - TODO Story: test making output and looking at it and then get back in touch

Bishoy and the Great Merge:
   - Tests to see if it was possible to compile new cooker with RadGen. Ethan was able to compile it -> confirmed. Just RadGen in there now, not MainzGen
   - TODO Kate: test compilation on Cedar and see how it works. 
   - Can make some time tomorrow evening and Friday to add MainzGen, and put radgen back together so it makes outputs the way it should. Will do this and then let us know
   - Julia can try out combined version, Sarah will keep using the standalone versions.
   - G4 is already a submodule so we know it compiles fine -can use the merged version and that’s fine
   - TODO Bishoy: go ahead and merge in resolution code to cooker - but call it something else, e.g. simulation

Doug:
   - Richard and Doug were discussing measuring radiative tail of Moller and Bhabha scattering. Could be published but depends on going down in beam energy and measuring elastic scattering or Bethe-Heitler process for positron
   - How low does the beam energy need to go? Doug says: they did 3 MeV there before. 
   - Aveen says you’d have to adjust the tune if you turned off the second cryomodule, but it would probably be doable. And 10 MeV is probably low enough to be useful. 
   - Get a student to calculate Moller cross section at those energies and fixed angles, so we have something to compare to. Basically get a prediction at 20 and 36 degrees. Calculate radiative corrections. Maybe a good project for Laura?
   - How much run time would we need? Unclear, depends on energies. Cross section drops off pretty fast at higher energies, and depends on what it is. But probably not much beam time

TODO Kate: go ask Aoife about visitors for the workshop

## May 3, 2023

GEMs status
   - Four working GEMs, but only read-out for two
      - At least one of the other four needs to go back to CERN for repairs
   - Doug will bring back two GEMs with read-out for one to MIT
   - Michael is trying to get more APV boards
   - Doug will ship two boards plus electronics to TRIUMF
   - 13 APVs per GEM: 8 on one side broken into two backplanes and five on the other side on a single backplane
   - If we don’t get any new APVs, and provided Michael sends the APVs that he has, we can instrument two GEM detectors.
   - Where is Michael trying to get new APVs? -> not clear but he loaned 100 to SPS. They need them. Some negotiation going on to get more made. Doug has 100 or 200 APV chips at MIT which he is perfectly willing to donate to someone who can make the boards. Need to be wire bonded, put onto a board with electronics, etc. Company in Genoa that does this
   - Timeline for SPS: next experiment is in January and next in March. Each have different requirements
   - Not unreasonable to just make more by September?
      - Doug is reluctant because the board and electronics etc is fairly expensive
   - No reason to leave the electronics at Hampton to have nothing happen with them when we could be using them at MIT/TRIUMF instead
   - All APVs that do exist at Hampton have been tested and work fine
      - All supposed to receive a modification to make them less sensitive to noise
   - Richard and Mike’s opinion: things shouldn’t sit idle. Richard willing to pay for Michael’s students to travel to MIT. Jan says: this is not so easy, travel is a problem for Hampton
   - Ship to TRIUMF right away. [TODO Kate: resolve agreement]
   - Jan asks: what’s he missing really? Is it just the APVs? Doug: yeah. He has three boards that could be populated with APVs, and could assemble a fourth board.
   - Outstanding question on insurance: [TODO Doug will talk to Karen at MIT] Doug thinks we self-insure. The question is liability. But they will establish that. 
   - Trip planning? Should we plan to be there for that?
      - Seems like not much point in going back to Hampton. Could instead go to MIT and gain experience with system there.
   - Jan: did you manage to set up the MIDAS system?
      - Doug: yes. Well, ask Ethan. But in principle yes.
   - All 15 APVs got their modifications done and they can pick them up today.
   - Michael might let them take a new 19 APVs! That is three entire GEMs worth of APVs. That is very good news

Simulation code:
   - Cameron got confused about some angles but has worked it out and understands it now. Was basically coming from overlapping volumes, and is sorted out now.
   - Now outstanding issue is just placing everything in the right place.
   - Asking Doug: how is the field map being generated? Where is origin for him, Chris, Doug, everyone?
      - Doug: origin is the centre of the target. More specifically, intersection of the target and the e-linac beamline. The front face of the iron yoke of the magnet is 500 mm away from the target centre at 20 and at 36 degrees. 
      - Aligning GEMs on top of detectors? -> in code, did a focal plane fitting to figure out where they should go. But Jan suggests that we should put them where they are in the CAD. TODO Cameron: email Chris to ask for the locations and dimensions that he’s using.
      - Aligning STL file stuff with each other? -> done.

Bishoy and the radgen compilation issues:
   - Working on debugging. Putting it into the same format as it was in Olympus. Having some fun with CMake.
   - Intends to get it updated by this evening and will then update the README and pass it to us for testing
   - Simulation will also become part of cooker.

Story:
   - Able to get updated master running

FLUKA/shielding
   - Safety report: with or without DarkLight shielding? Stephi: with.
   - Little paper on background measurements? Show what we did and what we expect? Sounds nice.
   - TODO all TRIUMF: Take new stable background measurements with nothing else going on. Take a temperature measurement too.
   - TODO Kate and Stephi: understand the difference between original background studies and data
   - TODO Kate, Mike, Stephi: go draw a picture of layout and what we want to do
   - TODO Ethan: start implementing what we draw and see what the rates are where the electronics will be located
   - TODO Mike, Stephi, Kate: investigate concrete block making/getting.
   - What we really need is the neutron rates.


## April 26, 2023

Cameron
   - Everything lined up. Main issue was that Solidworks is very proprietary with file formats and they don’t want to translate between things. But Chris found a little checkbox in exporting STL files that makes them line up now.
   - Now next step is getting new magnetic field in.
   - Doug said everything should be translated by a factor 0.9? What/why?
      - Ernie is changing the current to match the materials that the New Zealand guys have on hand. But gives roughly a 0.38 T field across the pole tips, which is higher than we want. We actually want 0.35. So multiply by 0.35 over 0.38 to get something suitable for 31 MeV (then an additional factor of 30 over 31 ish to get it down to that).
   - TODO Doug: adjust the values to put the nominal beam energy into the centre of the magnet
   - How does the code work to get the field down to e.g. 10 MeV? Just a linear scaling. 
   - So we want field strength = (MeVs you want to select for) * 0.35 / (31 MeV * 0.38)
   - TODO make merge request to upstream. Ping Kate when commits are there, even broken, so we can do a comparison.

Story
   - Does G4 run? Trouble with the executable, though everything seems to work. Problem diagnosed as missing field file.
   - Field file management: update this one?
   - Should we add new one to the server? Not yet, Ernie is still messing around. So instead, Doug should just send everyone this current version and we can go from there.
   - TODO Doug: circulate the current map to us, Story will use that instead


Bishoy
   - Waiting on knowing what’s happening with the resolution code before doing a merge
   - What to do with Radgen?
      - Can’t make the necessary library, lots of errors
   - What’s the format?
   - New plan: use old radgen from Olympus cooker and copy new files on top. Two TODO items there:
      - TODO: Understand what CMakeLists changes were actually made in standalone radgen and add in any that were useful and still work
      - TODO: Validate that copy-overwritten radgen inside cooker framework produces same results as standalone radgen so we know nothing got broken


Ethan and Doug are having “fun” at JLab

## April 19, 2023

FLUKA:
   - Have the results that were used for informing the collimator design
   - Still wondering about the identical result with the target in. 
      - With factor 10 thicker, it changes the distribution. 
      - If you turn off the magnetic field and leave the target in, we spray the whole hall - ok
   - Hypothesis: effect of thin foil is so small that it is basically unaffected and ends up in the same place. 
      - Checks to do: go to tinier binning and see if we can see something.
   - Outstanding issue with random number generator: same seed every time. Button for setting the random seed but it does nothing
      - Probably based on FLAIR interface.
      - Can check the seed that was used in the output

G4:
   - Cameron will chat with Chris on Friday. He made the stainless steel part and Harald made the chamber part and they used their own different starting planes in Solidworks which is why they’re misaligned. But he can just readjust them and that will fix that.
   - Next task is getting the magnetic field into the same spot as the magnets
   - Starting to run the G4 code - how’s that going?
      - Working on making sure everything is running correctly. Checking that the G4 install is good.
      - Next step is get it working

Bishoy
   - Going ahead and doing the big package merge: ready to go?
      - Yep! He will do that today. 
      - Will let Kate know when there’s an updated README and she will test


Jim will be ready by the 25th or the 2nd for the review of the vacuum components + target system.  
   - Couple of issues.
      - Exit from the vacuum chambers where the windows are on the spectrometers is an irregular shape, so no conflat vacuum seal. Would like to use an O-ring. They have a specific type which is radiation tolerant and are hoping it’s OK.
      - Currently looking whether we do a quartz window or a sapphire window there. Looking at which has the best transmission for infrared.
      - Material for the exit window is going to be 250 micron aluminum. We will build a test setup and test to failure. Aluminum is interesting: it bends/yields, and as it deforms it gets harder. So it won’t deform more. But they’ll test it til it fails. But can confirm they are not worried about it, as they have used these on BLAST and OLYMPUS before.
      - During non-experimental running there will be a cover over the windows to keep them safe.
   - TODO Kate: set up the review
   - Who will present? Who from DarkLight needs to be present?
      - Jim will present this.
      - Also needed: Chris, Doug H., 
   - Scheduling: propose noon on Tuesday, works backwards as need be
   - Angles: we are doing 20 and 36.


## April 12, 2023

Ethan, FLUKA
   - Collimator is in place
   - Looks like it’s picking up very little energy
   - Quite a spread of energy inside the dump anyway
   - TODOs Ethan:
      - What happens if we make the foil thicker or thinner
      - What happens in current real life situation: 6 mm 2RMS beam, no optics, no foil
      - Run a high statistics run: challenge that clusters don’t really support GUI running

PP-EEC
   - Yearly progress report
   - Anticipate answers for:
      - Is it worth running this experiment at all, given PADME etc? -> yes, we should do it anyway
      - What happens if we don’t get CFI funding? -> deflect softly; too early to speculate
   - TODO Mike and Kate: send trigger pictures to Ethan
   - TODO Kate: Get current number for e- angle to Ethan (Jim? Check with everyone.)
   - TODO Kate: send Ethan a photo of target chamber not in beam line
   - TODO Kate: update plot with new g-2 for Ethan

Cameron
   - Finished putting in geometries but they aren’t aligned
   - Bishoy: STL files have their own geometric offsets that don’t necessarily align with G4’s world volume.
      - Put each element in a mother volume and then you can move the mother volumes around
      - Jan: but these are all intersecting each other so the mother volumes don’t really work
      - Jan: is there any commentary in the headers in the STL files? Let’s take a look
   - TODO Cameron: check headers in stl files to see if there is any extra info we can use. If not, contact Chris and ask if he can export things in a way that matches. What about height and angle info?
      - If not, let’s think about what to do


## April 5, 2023

Cooker update
   - Bishoy fixed compilation problems
   - Will merge separate repositories into cooker by the end of the month so summer students can start with fresh version

Cameron
   - Able to start putting in the new geometry - set up code to pick up STL files in a directory by material
   - Not clear: angles of detector, old vs new
   - Separate rotatable volume for each spectrometer - good, can adjust angles
   - Bishoy: Can you have the GEMs in separate mother volumes too? Would be helpful for diagnostics because you can just turn one off separately, for example, to let you look at each arm independently. Also lets you check for overlaps (?) Cameron will investigate
   - Third thing is the magnetic field: where is it going? Does it move when you move the spectrometers
   - Question from Cameron: what material to use for “Dipole steel”?  Jan: let’s make it iron. And follow up with Ernie later
   - Added ability to record event seeds and replicate events: weirdly not a lot of documentation online, had to read run manager source code file (alas!) 


FLUKA
   - Thermal neutrons being ignored? Is there an energy cutoff?
   - Command for FLUKA that activates low energy neutron transport. Look it up and turn it on. 10 or 20 MeV? Everything we have is below that.
   - Look at defaults - which one are we running?
   - Find out what’s happening with thermal neutrons in here.


## March 29, 2023

G4 status:   
   - Cameron went through code for detector construction. Currently, making the entire world of the simulation as a vacuum.
   - Don’t worry about vacuum location to first order - just get the walls in place
   - Second order TODO: use shape of vacuum chamber to define where vacuum is, and outside of that should be full of air
   - TODO Doug: send updated magnetic field map to Cameron

FLUKA status:   
   - Aveen sent the field parameterisation and Ethan found some nightmarish error handling in FLUKA. Took some real digging to find some weird silent failure modes
   - Have run simulation with field in, and has an output but hasn’t looked in detail at it yet
   - But it’s very hard to validate that it’s really being used.
      - At first order, without validation, looks better than it did before but not as good as it should
      - Looks like field is being applied but not in the way we would have expected. Significant scattering in downstream beam line elements. 
      - Mike suggests that turning up the field by a factor of 10 or 100 should give a very visibly different output
      - Meantime, wants to compare in real scenario.
      - Send along first pass plots to Thomas and Aveen for debugging help? -> doesn’t want to alarm Thomas, but yes
   - Jan mentioned PP-EEC meeting: what’s that talk?
      - Show the things we’ve done: triggers, magnets, GEMs, slide on FLUKA saying where we are, etc
      - They’ll let us know soon

Story   
   - still on vacation

Aveen   
   - Redid calculations with new field maps for the spectrometer effects on beam line and it seems fine. Small changes.  

Bishoy   
   - Submitted proposal for LDRD but won’t find out the result for a while.  
   - Able to spend some time on Cooker stuff in the last couple weeks. Still trying to merge MainzGen into larger Cooker code.   
      - Notice that if he uses the loading script from me, Cooker doesn’t compile.  
      - Seems to be Root, though Cooker is supposed to be Root independent (? Ethan says maybe not).  
      - Needs root 6.26 to work with G4.  
      - Bishoy will play with environment to get to the bottom of what’s going on here.   

Doug
   - Sending some info to Aveen


## March 22, 2023

GEANT updates
   - Added storing of track ID for each hit and are now tracking which hits belong to what
   - Re-ran the background test with all scattering turned on. Now fewer particles making it: 2460 out of 100k (electron side) and 28 (positron side).  
2.4% of elastic scattered electrons going in right angle end up in the tracking detectors. How does this translate into a rate? What rate of electrons end up there from elastic scattering?   
  
Still working on implementing the new geometry and on storing the individual events so we can look at them.  
Add absorbers inside the vacuum chamber? A piece of sawtoothed carbon for example. Then the electrons don’t bounce off of it.   
Would this mess up the vacuum?   
Jan thinks that the issue is scattering off of the iron.   
Start by adding the vacuum chamber and the collimator to the simulation.   
Vacuum chamber could already solve this: could stop softer particles that bounce back.  
Otherwise, we could add stuff between the iron and the steel of the vacuum chamber.   
Key need to understand this: add the vacuum chamber and the collimator to the G4.
Required: shape of vacuum chamber to implement. Depends on: Doug, Chris, Ernie.  
Cameron can read STL files directly in, so just need him to receive the files.   
Can we use Chris’s simplified version? -> maybe too simple: good for FLUKA but not good for Geant. We really need coils-level detail etc.   
TODO Doug:   
   - Mediate with Chris and Ernie about up to date version of magnets, coils, vacuum chamber. As soon as the version we should use is ready, communicate to Cameron, Ethan and Kate about what the updated file versions are.  
   - Can we get separate files for separate materials? Request that Chris save individual STL files for individual components (magnets, coils, vacuum chambers, etc)

TODO Cameron:   
   - Once we get the updated STL files, import all three important components and check how the scattering changes.

TODO Story:   
   - Calculate elastic scattering rate into these angles. Validate with G4. 

TODO Kate:   
   - Help Story to get G4 working
   - Set up issue tracking in Git for resolution code

## March 8, 2023

Simple model for FLUKA - Chris and Ethan   
   - Ethan: this code doesn’t look like it has a good solution. Best thing to do, or simplest thing to do (or fastest) is probably to get a few drawings of the target from various projections, with simple dimensions, and he can just write it up in FLUKA. This other program (DAG MC?) is set up to import CAD files to FLUKA but you have to only have a CAD file as your input. Not practical in our case. So that’s a bummer. Also looked back at the first package and it looked like it wasn’t going to help because it turns everything into tessellated solids
   - Chris: can give 2D drawing of whatever he wants. Sizes, diameters, material composition. 
   - Ethan: don’t necessarily need all the ports. We basically just need the target chamber and spectrometers. Don’t care about coils, most of the ports, etc. Don’t need to worry about the table. 
   - Can we get all units in cm? -> yes
   - Start with target chamber. 2D top down and from one side. 
   - For later: proposed shielding? Ethan: yes but it’s currently way over designed. Ethan basically has that already.

Documentation
   - Agreed on using Overleaf for now and moving to git repo if we hit a plot limit
   - Invite link: https://www.overleaf.com/7575322312chhcncnddtds

Magnet parameterisation - Aveen
   - Finding some fun FORTRAN bugs
   - Looks like it’s converging. Should have something to send along in the next day or two

Rates at 50 - what are we doing?
   - Make Michael make documentation

Cameron - how goes it?
   - Can we get scattered rates?
   - Sent 100k particles into the existing angles
   - 9k made it into the electron detector
   - 2k made it to the positron detector
   - On the positron side, a particle would bounce off the bottom without losing any energy
   - Basically all the scattering was turned off. Turn them back on -> got a lot fewer.
   - Printing out additional hits when more than one happens in an event
   - TODOs:
      - Can we check hit multiplicity with signal electrons that don’t hit any walls etc in the meantime?
      - Can we move to storing x and y of all hits (not dx and dy), and store particle number, track number, and particle PID code?
      - Can we rearrange code to separate by event? This makes a hit multiplicity plot possible in code
   - Looking at interesting events in GEANT
      - Store track information for interesting events, then just look at it in ROOT later
      - Alternatively, save seed information and just exactly reproduce that event in GEANT later -> yes, do this one
   - What are the inputs?
      - +/- 5 OOP, +/- 2 IP flat.

Story
   - Working on getting GEANT running. It’s a pain. Ran out of disk space on computer? But also seeing some Xcode developer tools errors.

Do we want to skip the meeting next week? -> Yes, not enough people will be here.   

## March 1, 2023

Design review for spectrometer scheduling: which week?   
Preference for simulation time slot from Thomas?   
8 am Wednesdays.  
Ask Thomas what they should show. My guess:   
   - Drawings
   - Fields strengths, particularly interacting with beam line
   - Power consumption? Safety stuff? Supports/weight
   - Vacuum chambers: off-gassing? Window material (100 micron aluminum, 1011). Window dimensions.
Doug, Ernie, Jim, Chris.  

Ongoing tasks:   
   
Kate - working on cross section calculations vs angles with alternative generator/computation. Validation is taking a while; still need to do phase space cuts.  
Aveen - field parameterisation. Divided up steps with Thomas. Need to take measurement info from our own quads and from the PMQs. We finally got some emails through, so she has what she needs now.   
Stephi - helping with field parameterisation; she and I should email Ethan with next steps for beam line shortly. Will include collimator design and directions on getting power estimate.   
Ethan - waiting on inputs from us and on the new geometry; helping Cameron. New inputs promised to him shortly. Geometry for DL largely the most annoying factor he has to worry about.   
Cameron - G4. Mostly has things running. Can we find the code that does scattered particles, and where they end up?   
Story: currently working on code restructuring. Now that we know he is staying, should we reorient towards G4? Conclusion: yes.   
   - Jan says learn “proper C++”. Story did this at Stanford before so he’s more or less set.   
   - Get in touch with Cameron to learn G4
   - Not version 11
Doug and Cameron - work on making simplified STEP file that we can import into G4 or FLUKA.  
   - Anyone: check wither STEP file is included in most recent directory. If not, make Chris make it
   - Doug will edit the files to make simplified shapes
   - Cameron will check import as STL file 
   - Ethan can work with STEP file as input
   - Cameron and Ethan both need materials list and they will do the assignment.
Bishoy: writing LDRD for DarkLight. If approved, it brings his time and possibly a little money. Try to get funding for GEM electronics?   

GEMs:   
Jan says: don’t worry from a physical perspective. Question is timing resolution.   
30 ns? 50 ns? What is the rate?   
Still open questions.   

Collimator for the spectrometers: design?   
On Doug’s TODO list.   
Flange on the vacuum chamber of the spectrometers. Inside that flange is a collimator. 2 cm of tungsten with a rectangular opening with 1.5 and 5 degrees acceptance. Small enough that we don’t hit the sides? Depends on particle energy.   
Can get distance from Chris.  
TODO Cameron/Story/us: get this into the G4. Can we get a good description?   
Not good to do full model, would need a simplified model without screws and so on.  
Ethan has warned Chris that we’ll reach out to him on this.  
Doug can edit step files   

Documentation?    
Kate promises, but not on MIT wiki.  

## Feb 1, 2023

Ethan
   - FLUKA updates
      - Got the beam directed into the dump!
      - All quadrupoles after the last bender (5 and 6) are not being used.
   - Want to take DL geometry from G4, or try to build it in here? 
      - Could use shielding wall as a test case
   - Could we do two things in parallel?
      - Run with beam parameters from name (75 MeV, 1.3 mA) with more stats and see if it does indeed look like report
      - Yes — verify what’s been done
   - TODO: 
      - TRIUMF: send Ethan [something]. FLUKA can do simple magnetic fields but not clear how to do something complicated. Can we do dispersion right after dipole or something?
      - How to translate beam shape downstream of target into model?
      - Doug: send exact locations of target etc to Ethan. 
   - Summary is three things to test
      - (0.) Get this running on Cedar
      - 1. Existing model - does it match SAR from 2013 when we run with higher statistics?
      - 2. Existing dump - can we reproduce what is there in real life (this one we could compare to measurement) 
      - 3. Adding target & worrying about beam transportation. Do DarkLight geometry. 
   - Note: 2 and 3 above (the realistic geometries) should be at 30 MeV and 333 μA to max us out at that 10 kW level

Cameron:
   - Collect rest of Chenxi’s commits and fix merge conflicts
      - At same time, figure out what he was trying to produce and maybe add some flags or handles to make switching easier
   - Then move on to implementing more geometry
   - Goal is to have target chamber, beam pipes, etc added

Story:
   - Angles update given - very helpful
   - Do we want a new foil material? Thicker aluminum? And/or try the half micron?

Kate
   - Not got cross sections yet, but got some time to work on it and will aim for next week

## Jan 19, 2023

Accelerator side
   - Aveen has field maps from Xiaqing and is checking impact of spectrometer fields on beam line. Big or small? Work in progress. This configuration is the most extreme so if it’s good then we are good
   - Ethan is continuing to work on Fluka; preliminary plots exist but getting statistics up in reasonable time frame is ongoing. 

Framework
   - Bishoy is working on plan. Cooker directory layout is in Git.
   - Moving generators into overall framework - some issues with radgen compilation
   - Jan says that Olympus framework contains radgen already in it - should start from there
   - Everything included so far is still a submodule and at some point we just have to push the button to move the source code in
   - Resolution code (g4) is already in there.

Detector orientation/MainzGen swap
   - Going through Story’s cross checked table
   - Jan suggests we keep pre-swap angles for two reasons:
      - Sensitivity and overall rates are basically the same post swap as pre swap. It’s just that some other location appears as better.
      - Singles e- rates are lower and we need this for GEMs.
   - If we build to pre-swap angles then it will work, will operate safely, and will give us reasonable sensitivity pre or post swap
   - Can we afford silicon pixels? No.

What current will we run at?
   - 300ish is stable for the machine. Below that, while the beam position stays stable, the current floats around basically uncontrolled.
   - Poses more of a challenge for the experiment when we go to higher current because we have higher rates and are already struggling with those
   - Whole accelerator designed around ~300 microA+ currents. Can’t realistically go lower.
   - Different material than Ta? Titanium? 
      - How do you identify what’s good? Compare multiple scattering for equivalent thicknesses (for cross section)? Cross section is * Z^2
   - Narrower foil? Can we do 0.5 μA? Very hard to work with, though they are sold.

Tests TODO:
   - Take each angle combination, or whatever. At the current that gives us 5 MHz of e- singles rates, what is the sensitivity? What is the best configuration that has stable current and controllable e- singles, pre- and post-swap? [Story]
   - Check other possible foil materials [Jan]
   - Send radgen setup to Bishoy [Kate]

## Dec 7, 2022 (not standard simulation meeting, I think)

What we have
   - Everything input to sensitivity looks good now. RadGen is good, NOE is good, reducible background peaks at zero as it should. This is true for both swapped and not swapped
   - We have draft of dependence of sensitivity on various factors
What we need
   - Confidence that the sensitivity calculation is right. Why does it look different post swap when the inputs look basically identical?
   - Confidence that nothing else was affected by e+/e- swap (I don’t think it was)
   - Remaining plots to demonstrate that we can make a call about the angles.

Tasks:
   - Story: debug sensitivity calculation. Why does almost identical input give such different output? Make post swap plots look good.
   - Julia: make script(s) to produce the histograms listed below. Make slides with plots and bullet points describing them; conclusions to be drawn from them.
   - Kate: help students, make radgen faster, validate that e+/e- swap

Plots that we want to show to make decision:
   - First, relevant energies are: (30, 31, 32 MeV) @ 13 MeV mass; (50, 52, 55 MeV) @ 17 MeV mass. Let’s pick 31 and 52 (?) as “nominal”
   - Plot 1: standard sensitivity 2D swoopy plot at each of the above to illustrate that the difference with angle is not massive.
   - Plot(s) 2: 1D slice through a few bins below and a few bins above optimal sensitivity. X axis: angle of e+ or e- spectrometer; y axis, sensitivity. So just pull directly from Plot 1 but make it easier to assess y axis variation. Point of plot: show that the dependence on angle isn’t huge.
   - Plot(s) 3: Sensitivity versus beam energy for an “as built” system. So: pick angles that are best at 31 or 52 MeV and don’t change them at other energies. DO change central momenta to be best fit at that energy (so basically just running the optimisation at those angles). X axis is beam energy, y axis is sensitivity. Point of this plot: if we build a system with angles optimised at 31 MeV, but run at a different energy, what is the effect?
   - Plot(s) 4: Same as 3 but this time use the best angle for each beam energy. Point of plot: if we actually get the scenario we plan, how much do we benefit by turning up energy?
   - Plot(s) 5: Effects of acceptance in theta. At each of 30, 31, 32 MeV, pick best angle and plot x axis = theta acceptance between 1.2 to 2 degrees. Y axis, sensitivity. Point of plot: how much do we lose; how much does it vary depending on our beam energy choice (probably not much).

Validation procedure for the decision plots:
   - Spot check that sensitivities match what they look like they should be from the appropriate 2D plot they were pulled from. Especially if sensitivity calculation fix goes in separately from whatever these plots use
Validation procedure for the sensitivity calculation fix:
   - Should not be very different from original (pre-swap) result: we know logically what angles we want, roughly.
   - Should match opening angle we can approximate with some rough kinematics

Discussion in the meeting
   - Change to 45, 50, 55 —> optimise for 50 
   - Jan made the good point that run time is more expensive than a new chamber
   - Decision to defer 50 MeV decision to later date. Study several energies in that range and put off a final call on 50 MeV with the idea that we could make a new chamber
   - Reminder that Chenxi is going to work on checking the hit locations in the scintillator plane. 
      - We can also do this for a restricted acceptance (actually 20%) to see how that changes distribution
   - Number of channels: would rather have 48. Jan could design a board without FPGA

## Nov 17, 2022

Chenxi updates: showed nice slides
   - Has field file from Doug and updated magnet geometry from Chris
   - Needs tips on how to open field file
      - TODO Doug: send a program to Chenxi with how to interpret it
Sensitivity updates
   - Discussed why we don’t have any electrons at negative angle
   - TODO Julia: push fancy histogram code
   - Story will think about the negative angle electron question and if he knows how we can fix 
   - Mystery continues
   - TODO Kate: ask Jan to meet next week about this issue


## Nov 10, 2022

Focus of meeting was planning towards collaboration meeting.

Three weeks from today: have results ready
Chenxi will be there
Story and Julia will not - but might connect on zoom

Get Ethan to work with Chenxi -> TODO Kate is email Ethan and see if we get 50% time.  
For meeting: list from above.  
Additional: nothing, is a good list.  
Possible? Yes, if we get Ethan.  
After confirming with Ethan, send email to both Ethan and Chenxi with list of points for meeting.  
20 minutes - roughly 10 slides, 10 minutes of discussion, on these points for the collaboration meeting.  

Second category: the Julia and Story category  
   - Final validation that we can reproduce Jan's rates slash projected limits/reach from DL. Story - basically done. Outstanding issue is positron rates: Jan's values are not problematically larger but noticeably larger. Problem gets exaggerated at higher energies. Difference not solely attributable to phase space? Worst is factor of 2 away from what Jan has. Coincidence rate is consistently dominating. 
      - Environment - fix - send advice?
      - 1 look at the plots and see if something is cut off
      - 2 the big range that Dean had? -> 
      - 3 way to probe the phase space? -> Not one simple peak in the acceptance. Worried about that fact. Does seem to be angle dependent so will do angle at a time
   - Updated sensitivity plots at 30 and 31, and with 1 degree variation 
   - Exclusion plot at 30, 31, 32 - and matching Jan's

Third category: Jan, Bishoy, Ethan, me?  
Bishoy - take the lead on organising this for the collaboration meeting?  
Can send a few slides with the overall infrastructure plan.  
Currently doing: taking Chenxi's code and making it part of Cooker framework. Set it up to automatically compile alongside DL cooker, or elect not to compile if you want just the rest of it.  
Bishoy will make diagram of the plan to put everything together into a single software flow and we will iterate on it next week in preparation for collaboration meeting.  


## Oct 27, 2022

Chenxi update
- Changed the detector gap to 3 cm and the resolution got a bit worse because particles that otherwise were getting lost before they hit the 2nd screen at all are now hitting it and contributing
    - Electron spectrometer
    - dy peak for signal tracks: peak at 1 cm, std deviation 2 cm
    - Scattered background: peak at 3 cm, std deviation 1.6 cm
    - Positron spectrometer very similar
- Hasn’t imported the new magnetic design yet, just got it from Chris two days ago
    - Check if rate of background ending up in spectrometers goes down
    - TODO for Chenxi: Study actual acceptance:
        - Generate a scan of particle gun electrons covering full expected angle acceptance, plus a bit, and central momentum to +/- 25%
            - Map which particles make it to the focal plane
            - Make a statement of acceptance as a function of both angles and momentum

Story update
    - Working on the positron phase space thing. Playing around with how to automate it.
    - Also going to use the central momentum estimator to give us a plot of best momentum versus angle
- Doug: get code working on MIT clusters

Cameron: met with Ethan on multithreading code - each thread is reading the Mainzgen file on its own, and that’s causing all threads to run the same events from the start of the file

## Oct 20, 2022

TRIUMF: busy with triggers at present

Story: hoping to ask Jan about his values in the TDR.
- Has been able to get the correct rates in the TDR, matching Jan
- One exception is the positron-only rate. Any differences?
    - Need to change the cuts - done
    - Also need to change the ranges - they need to be bigger
    - Example is the files in git that have noe in the names. Angles need to be made larger

Chenxi: 
- Showed plots of x and y locations of hits from signal versus scattered electrons, as well as dx and dy between two gem layers
    - Differences were quite large - order of 10 cm or so for scattered background
    - dy is most useful item, as peaks negative for signal (going outward) and positive for background (scattering backwards)
- Add vacuum chamber to model? Need to get updated model from Chris
    - TODO: ask Chris for the updated model and get it imported in to Chenxi’s code. This should include the vacuum chamber inside the magnets as well as adding the window at the back and top. Check on whether top window exists in model yet or needs to be added.
    - TODO: move GEMs closer together (3 cm gap)

Cameron
- Working on getting Chenxi’s code to run in multithreaded mode. Got it working but get some weird results where the program freezes at the end. On 10 or 100 events it runs fine and finishes but on 1000 events it sometimes just fails to finish
    - TODO: Chenxi to push to Git
- How fast is the speedup? Quite a bit

Bishoy
- Last time, asked us to try installing DarkLight Cooker on Cedar. We all failed to do the homework!
- TODO Story: test that it can be installed on Cedar
- Bishoy has instructions in the Readme
- In principle should run right out of the box
- Other stuff: has strategy questions now. Everything is ready to compile and so on, got all the graphical tools up and running 
    - Here we include the various kinds of G4 reconstruction code etc, so that we have various geometry files taken into account
    - Need gdml files: this is an encoding of the G4 geometry
    - Can we work on integrating resolution code? Yes. But all he really needs is gdml file
- So then summary:
    - Resolution code included in some format in software framework (e.g. submodule) [side note: rename eventually]
    - When updating any of the geometry in g4, just run something to generate new gdml locally
    - Ethan has experience with smart time-stamping etc for this and how to integrate nicely
    - End result: gdml is updated whenever geometry is updated, and is never committed (love your .gitignore)
- TODO: Bishoy to talk to Ethan about how to make this happen and build similar system

G4VPhysicalVolume* W = G4TransportationManager::GetTransportationManager()->GetNavigatorForTracking()->GetWorldVolume();
G4GDMLParser parser;
parser.Write(“darklight.gdml", W, true);

## Oct 6, 2022

Chenxi
- 300 events, 11 events hitting focal planes in e- and 7 in e+
- Can’t go over 500 because of memory leaks
- Q: energy of particles you are shooting in? 30 MeV.
- Next step: adjusting acceptance out-of-plane and finding & squishing segfaults

Julia
- Has been doing trigger work this week

Story
- Has written up his own scripts to do rates without the whole batch paraphernalia
- Has been able to corroborate first row in the TDR pretty closely. 
    - MainzGen has bin width at 0.025 but we have experimental resolution 0.12. To replicate noe rate (single positron rate) had to integrate MainzGen output explicitly within two bin widths of signal value. 
    - Doing this gives exactly the TDR background rates —> validated???
    - Will push the script and we can take a look
    - Should look at signal normalisation next - can we validate that? Compare to exclusion plot or get rate from Jan if he has it


Bishoy: Cooker progress
- Got some help from technical people this week and is able to install it. Will write a README and then Julia and Story will test it
- Bishoy wants to look at geometry implementation next. Ethan familiar with this - help maybe?
    - What geometry? We have a MC geometry xml. Want to use both pseudo data and actual data to get hits in Geant4. Holdover design from Olympus and Muse. Simulation is source of truth for geometry. Implement all your alignment etc in Geant4 and it gives you a html or xml like file with geometry structure. Then your track reconstruction etc is done by accessing that to know where your detector elements are when you’re trying to put that together.
- Can Chenxi give gdml file to Bishoy? Still some work to do on the detector implementation etc in Geant4 but it’s a starting place
- How up to date is the magnet file? Unsure how much that matters at this stage. 
- To Ethan: how can we visualise the existing geometry using vsco? 

Cameron
- Last week had issues compiling resolution code. Worked it out and now it’s looking good
- Working with Chenxi on getting the resolution code to work in multithreaded mode

Next week, talk to Aveen about Fluka

TODO for Kate: estimate number of scattered electrons of any energy headed into the spectrometer in a given event


## Sept 15, 2022

Status and todos:
   - Chenxi working on magnets implementation in Giant
      - Some discussion of how best to test. Step 1 can be just sending a particle gun of ~30 MeV electrons directly into each chamber. As a step 2 we can export tracks from radgen and send those in.
   - Established that Jan was using DL13_31. Story will try it out and we will compare rates etc to see if we can validate results against noted this configuration
   - Julia is getting things running on the batch and can test to lower and higher angles (down to e.g. 15, up to e.g. 50). Let’s see if we obtain something matching
   - Bishoy has got a Compute Canada account now; will try it out and report back
   - Aveen: making progress, confident in end of the month ETA
   - Kate will be gone next week; Jan will run meeting


## Sept 8, 2022

Julia and Story: will test out that they can run sensitivity code and reproduce Dean's plots, before going on to do new studies with updated parameters, smaller angular acceptance, etc.
   * install radgen and mainzgen
   * See if running scripts works
   * Story: do you have access to a batch system? No - get cc account
   * Otherwise just extract and play with run commands: can do a lot with them as-is.
 
Chenxi: begin implementing spectrometer itself into Geant. As discussed by email, need to start checking scattering of background electrons. If time, add trigger scintillators.
Importing magnets to G4: Jan will send code to Chenxi explaining how this works. Basically go to STL files and import from there.
Make it modular so we can just port in new STL files etc.
GEMs still to be updated to real thickness
Add triggers to this? Chris V can add in CAD and we can import from STL the same way.
 
Aveen: with Thomas, complete beamline layout
 
Soon: should schedule a dedicated meeting to discuss code framework and how everything will fit together


## August 25, 2022

Form factor for Ta nucleus in the code? Not that we saw - looks like written for protons  
Simplistic way to do that (not as point like as proton) or complex way to do it  
Get adding and subtracting of coherences to give this wave-like effect when you use the simple form factors  
Ethan: probably uses just a multiplicative factor, keeping it simple  
Often uses his own spline form factors  
But this is all in the realm of nucleon, not nuclear, form factors. Just electron-proton scattering.  
Calculations for radiative processes cares a lot more about Z^2 than about anything else.  

Jeff: Do we measure all the way up to the elastic peak with the spectrometers? Can we get there?  
Doug: will be heavily forward peaked, do we get far enough to see much?  
Jeff: will be tail coming down from elastics and that’s our dominant singles rate …  
Doug: if we look at the elastic we’re reproducing Hofstadter’s work and measuring nuclear radius.  
Jeff: has it been done on Ta? Has been done on lead but not clear here.  
Maybe interesting.  
Scanning around in magnet current to get an idea of the singles rate makes some sense, even if we don’t have much use for the elastic peak.  
Ethan: thinks it’s a nice calibration point, we could just do it.

## August 18, 2022

Dean showed optimisation versus angle plot and an exclusion limit plot. Good other than worries about normalisation.  
RadGen: Dean reports that we are still missing that factor 10^5 and can’t figure out where it is.  
Jeff asks: is this coherent scattering only? We don’t know.  
Cite Jan’s thesis as the best reference we have: https://www.osti.gov/etdeweb/biblio/21403504  
TODO: follow up on thread with Jan to say we are still missing our factor.  
Can we get a RadGen focused meeting with Jan in it? He may take time off after PSI so we may need to schedule farther down the road. 
 
TODO: set a discussion with Bishoy and Jan to lay out plan for framework development.

Do we need to reschedule meetings? Current time remains fine for people connected. Check again in a week or two.

## July 28, 2022

Vancouver: all code running, output units known (if processes still in progress of being understood). Beginning to put together scripts that can combine everything into signal and background invariant mass histograms.  
Next steps?  

Austin: what is the histogram called “x”?  
Dean: E/beam energy.  

Cooker: input is measured data file. Convert from Midas to ROOT and analyse.  
GEMs give you 1D strip patterns.  

Simulation: produce 2D hit information in the detectors.
Generator -> Geant4 -> hits. For signal and background.  
Conversion from G4 hits into data which looks like detector.  
All of simulation was a cooker plugin in Olympus.   
Jan thinks we should have code for the digitisation in sim inside of Cooker.  

Fork Muse code and rip out everything which is Muse, to start.  
That keeps just the framework and the GEM code.  
Bishoy has used Cooker for JPark already (TREK) but no GEMs.   
What does he want as input? Better to check with Jan to get what’s needed for GEMs.  
Jan: just hit coordinates in local coordinate system of the GEMs.  
Then we create signal and background.  
One object called RunInfo with certain fields like run number as metadata. 

Jan convinced Kate to make a single giant repository with all packages within it rather than keeping simulation separate from reconstruction.  
We will have both generators, the Geant4, and Cooker all as submodules which can then see each other, e.g. so that the Geant4 processing can output the data format wanted by Cooker.  
No macros.  
Here are Jan’s tutorial videos on Cooker: https://www.dropbox.com/sh/w0kyi0s23d29oxo/AAD7uNZDr7gA7w_ujzu5ZZyGa?dl=0   
Jan’s TODO: make stripped-back Cooker with GEMs digitisation (copying Muse version) and put it in the repo. 

Next meetings: Jan will send a Zoom.

## July 21, 2022

Very brief meeting.

Dean: has RadGen running but we don’t know what it does. TODO: determine units, find documentation on processes, etc

Chenxi: has made first pass of documentation on reconstruction, see here:
https://www.overleaf.com/8843413494thgpbtcjvdbq 

Aveen: is getting Opera running on a desktop to check on radiation conditions

TODO: arrange magnet meeting for week of August 1 to converge on response to permanent magnet guys. 

## July 14, 2022

How are we doing? Round table.  

TRIUMF: sidetracked by trigger work this week; getting back on track now. Next up is Dean being able to launch batch jobs on cedar - some technical issues but should resolve them today.  
TODO TRIUMF: commit latest changes and merge into master, with README instructions  

Austin: got the code running on his computer. Next step from his group is not clear. Maybe try the angle acceptance. 

Aveen: still awaiting a fix from me on GEANT. TODO Kate: fix it!  

Bishoy: idea is to help in some developmental role. Wanted to catch Jan and Wouter. Will send them an email and we can work something out. In the meantime at least trying to compile some of the generators.  Will start by seeing if he can get resolution code working on his system. Bishoy is interested in data reconstruction software framework.  

Chenxi: update on todo item was writing documentation on the reconstruction code. Did some test in Geant4 to see how well the particles converge on the focal plane. They don’t converge exactly, it’s a bit curved. Showed us a plot - looks not terrible, but indeed visible effect. 

General questions?  
- Bishoy: Cedar has geant4 etc right? Yes. Can he get an account? Yes - I’ll send him info. TODO. One of the things Bishoy had an issue with before is file ownership. Can we make a shared repo for e.g. other geant installations? Probably - to be determined.  


## June 30, 2022

Angle of the A' before it decays in the lab system: should be forward peaked (and it is)
Decay angle: essentially a measure of how asymmetric it is; if this was 90 degrees we would have symmetric placement spectrum.


Re the new approximations from Dean, do people want this in master? Yes - but specify how to use hand tinkering versus the approximations. Put it in README

 
Normalisation explained by Jan: background is normalised to a given luminosity (microbarns). Signal also comes out in microbarns but instead of assuming a fixed mass it's a range of mass. Pick the bin where the mass you want is in and say the cross section over that bin doesn't vary, so that's the right cross section, and then you multiply by a scale factor.
Me: what scale factor?
Jan: this paper https://arxiv.org/pdf/1303.2540.pdf Equation between 13 and 14 where delta M is bin width in your histogram. Multiply by single bin normalisation; bin width is delta M in here.
Cross section sanity check: yes the QED production is smaller than the resonant A' production. 
Actual signal distribution will be a Gaussian with width = 125 keV and normalisation = that


Random background: is RadGen the correct thing to be using? Yes. Has anyone tried it yet? -> Maybe Wouter, he got it so it can compile
Jan thinks we have to run "advanced_test" (?) which was hacked into the tests in order to get something out quickly. First argument is random seed, 2nd is beam energy (MeV). Clean up and document? Jan thinks everything is in MeV
Calculation: positron rate * electron rate in other spectrometer/ beam bunch rate, doing it all in hz
Electron rate: this actually also gives us a cross section. Gives us an average rate in the acceptance. We want to change that so it can read the config file of the other one. Might be in cm^2 or cm^-1 or something.
Will need to do an additional run with MainzGen with electron acceptance turned off so we just determine acceptance from the positron acceptance alone. That gives positron rate. Note this will change the ranges again so we'll need to re-tune. But there's already a flag in the code for that.
Careful with the radiative generator. One setting needs to make a TFoam (?) first and that takes forever. So don't do that. Cross section is peaked for ISR close to the electron direction but not quite, so you have to force generation in this other range.
Tfoam samples the phase space and makes approximate cells with equal rate and then goes from there. Not what we want here but interesting!
The mode that's in Jan's script should do what we want.


Quads: right now the design is where we can't get the magnet on. Need to know where to put the screws. Mainz had some interest in building these. Need everyone to agree on the design. 
TODO: can we schedule a meeting to converge on the quads in the next few weeks? Then we could begin manufacture.

Spectrometer sim: have updated field with the new design from Harald. Still need to figure out what's going on in the overlap region: the field is in a box around the spectrometer (i.e. field outside the spectrometer is included too) - what do we do where the two fields overlap? Add them? Cut them? Chenxi has already solved this.
So then next step is to go ahead and get resolutions.
Two things not perfect in there: some thickness for the GEMs which is not the true thickness, and no layer for the vacuum volume - needs to be a window at the end of the spectrometer. Are we doing proper spread along the target thickness for the outgoing tracks? Like, should go from a random vertex inside the target not (0, 0, 0)? Chenxi - yes. And it's a 1 micron target? (Unsure). So what's not included is random scattering of incoming beam in the target before we radiate the new particle. Probably a minor effect.
TODO for Chenxi: document how the reconstruction works, in words/equations/diagrams as well as in code comments. Appendix for TDR?

## June 23, 2022

* Discussed Dean’s work automating parameter selection 
    * Central momentum looks good for symmetric angles
    * Still thinking about scattered electron energy range
* Talked about background estimation: how do we get random backgrounds? No one has tried yet
* Coordinate system: theta is around horizontal plane, 0 is along beam line and it’s positive and negative out the two sides. Phi is around the z axis and goes from 0 to 2pi: when theta = ~ 1 degree, all values of phi are pointing down the beam line 
* Ethan will try to organise wiki into folders
* Ethan brought up abstracts for DNP: how many talks should we submit? We will discuss more in DL meeting on Monday

## June 16 2022

Conclusion re scheduling: we will do weekly meetings
 
Discussion on MainzGen
* Ask Jan - no one else knows about the configurations or is using them
* Austin is working on the same problem - we should definitely team up to save everyone time
* No idea re backgrounds
 
Discussion on GEANT4 resolution code
* Ethan merged in various MRs:
    * Wouter updating the CI
    * Mine with the big merge in from Chenxi
    * Lots of cleaning from Chenxi. E.g. checking that
* Add to spring cleaning wishlist: path management for inputs and outputs
 
Discussion on accelerator sim
* Was tip from Wouter useful to get things working? No -> different error.
* FLUKA: Not Aveen's job, TRIUMF should hire an expert
* Task for Kate: unstick Geant workflow somehow on Cedar
* Aveen is working in beam optics model now that she has details for new quadrupole
 
Discussion on workflows
* Task for Kate: make instructions on how to do development so we don't diverge
 
New student: Austin is working on the GEANT code
Austin and Chenxi should be working together, and Chenxi's ongoing task is magnet stuff in the resolution code
Jan wanted to see if we could run the generator and see if Austin can do the analysis on that.
So that is with MainzGen.

Minutes not taken for earlier meetings.