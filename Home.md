Welcome to the Neuromatch-2023 wiki!

### Steinmetz, Nick; Zatka-Haas, Peter; Carandini, Matteo; Harris, Kenneth (2019). Main dataset from Steinmetz et al. 2019. figshare. Dataset. https://doi.org/10.6084/m9.figshare.9598406.v2

![](https://figshare.com/ndownloader/files/17388203/preview/17388203/preview.jpg)

**Main dataset from Steinmetz et al. 2019.**

**Companion code located at https://github.com/nsteinme/steinmetz-et-al-2019.**

**Raw behavioral movies located here: https://doi.org/10.6084/m9.figshare.9702302**

**Raw local field potential data located here: https://doi.org/10.6084/m9.figshare.9727895**

**Data also accessible via Open Neurophysiology Environment (https://figshare.com/articles/steinmetz/9974357) and in Neurodata Without Borders format (https://doi.org/10.6084/m9.figshare.11274968).**

**This dataset contains both spiking and behavioral data.**

**Spiking data is provided after spike sorting.**

**Behavioral data includes wheel movements, pupil area and position, stimulus information, choice information.**

**Detailed information about the files provided can be found here: https://github.com/nsteinme/steinmetz-et-al-2019/wiki/data-files**

**When extracting the zip file provided here, you will get "allData.tar", then extract that tar file to get individual .tar files for each recording, and then extract each of these. It is convenient to do this last step using WinRAR in Windows by selecting all, right-clicking on one of them, and choosing "extract each to separate folder".**


`alldat` contains 39 sessions from 10 mice, data from Steinmetz et al, 2019. Time bins for all measurements are 10ms, starting 500ms before stimulus onset. The mouse had to determine which side has the highest contrast. For each `dat = alldat[k]`, you have the fields below. For extra variables, check out the extra notebook and extra data files (lfp, waveforms and exact spike times, non-binned).

* `dat['mouse_name']`: mouse name
* `dat['date_exp']`: when a session was performed
* `dat['spks']`: neurons by trials by time bins.    
* `dat['brain_area']`: brain area for each neuron recorded.
* `dat['ccf']`: Allen Institute brain atlas coordinates for each neuron.
* `dat['ccf_axes']`: axes names for the Allen CCF.
* `dat['contrast_right']`: contrast level for the right stimulus, which is always contralateral to the recorded brain areas.
* `dat['contrast_left']`: contrast level for left stimulus.
* `dat['gocue']`: when the go cue sound was played.
* `dat['response_time']`: when the response was registered, which has to be after the go cue. The mouse can turn the wheel before the go cue (and nearly always does!), but the stimulus on the screen won't move before the go cue.  
* `dat['response']`: which side the response was (`-1`, `0`, `1`). When the right-side stimulus had higher contrast, the correct choice was `-1`. `0` is a no go response.
* `dat['feedback_time']`: when feedback was provided.
* `dat['feedback_type']`: if the feedback was positive (`+1`, reward) or negative (`-1`, white noise burst).  
* `dat['wheel']`: turning speed of the wheel that the mice uses to make a response, sampled at `10ms`.
* `dat['pupil']`: pupil area  (noisy, because pupil is very small) + pupil horizontal and vertical position.
* `dat['face']`: average face motion energy from a video camera.
* `dat['licks']`: lick detections, 0 or 1.   
* `dat['trough_to_peak']`: measures the width of the action potential waveform for each neuron. Widths `<=10` samples are "putative fast spiking neurons".
* `dat['%X%_passive']`: same as above for `X` = {`spks`, `pupil`, `wheel`, `contrast_left`, `contrast_right`} but for  passive trials at the end of the recording when the mouse was no longer engaged and stopped making responses.
* `dat['prev_reward']`: time of the feedback (reward/white noise) on the previous trial in relation to the current stimulus time.
* `dat['reaction_time']`: ntrials by 2. First column: reaction time computed from the wheel movement as the first sample above `5` ticks/10ms bin. Second column: direction of the wheel movement (`0` = no move detected).  


The original dataset is here: https://figshare.com/articles/dataset/Dataset_from_Steinmetz_et_al_2019/9598406