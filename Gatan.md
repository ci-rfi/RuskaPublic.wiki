# Gatan training notes


## Temperature

* Orius
	* Working temperature: + 10C
	* Shutdown temperature: +20C (or +18C which is the cooling water temperature)
* K2
	* Working temperature: - 20 C
	* Shutdown temperature: +20C (or +18C which is the cooling water temperature)
	* Annealing temperature: + 50 C (the process takes 12 hours)


## Warming-up procedure

1. Go to “Power User” mode
2. Check the camera status from the “gear” icon. (If anything is wrong, email @Natalie ( [natalie.hackett@ametek.com](mailto:Natalie%20Hackett%20%3CNatalie.Hackett%40ametek.com%3E) )
3. Go to “Camera” tab, then “Temperature”
4. Click “Yes” for the pop-up windows
5. Set “target temperature”, and start

NB For longer warm up (eg when not using for many days) use the Camera config menu to alter the temperature.  This does not have a timer.


## Shutdown procedure

1. Retract detectors; warming them up
2. Close GMS - don’t mess with the hardware when GMS is open
3. Turn off Gatan PC (recommended)
4. Turn off _Temperature Control_, _Processors_, _Digitiser_, _DigiScan_, _Orius controller_ in this order. (Restart follows the same order, NOT the reversed order)


## Restart procedure

1. Turn on _Temperature Control_, _Processors_, _Digitiser_, _DigiScan_, _Orius controller_ in this order. 
2. Turn on the Gatan PC; the process can be slow (> 5min), so be patient
3. Password is $admin (U/name: valuedcustomer)
4. Wait for 3min after the PC is turned on, then start GMS


## Venting procedure

1. Retract both detectors
2. Warm both detectors to +20C 
3. Some environmental control is done by JEOL automatically 


## Reference images

* Gain reference images are saved in “Computer -> OS (C:) -> ProgramData -> Gatan -> Reference Images”
* The “x” in “____.mx.dm3” corresponds to different modes
* Reference images are not corrected for rotation and flip, so if taking raw data, this will need to be handled manually
* Dark references are stored in the hardware and can be retaken very quickly


## Other notes

* Camera modes are 0: linear mode, 2: Counted mode and 3: Super resolution mode.
* Aim to collect the counting mode gain ref at +-50% of expected counts.
* Gain refs are located in ProgramData/Gatan/References/
* Hardware dark reference is taken on the fly.  I was told that you can force a dark gain by changing the exposure time.
* Gain references are 180° not flipped.
* The camera only has 1 shutter (pre-sample).
* Remember to warm up the camera before venting the column (cold trap).
* Don’t turn off anything when GMS is running.
* Don’t click too fast in GMS.
* Quick scan button (I’ve not written down where this is, but its somewhere near the image of the camera). This brings up a control panel with various lights indicating status of camera components. An orange light indicates a problem. If resync doesn’t fix the problem (orange -> green) generate a log report and send to Gatan.



