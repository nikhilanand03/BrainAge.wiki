There are two preprocessing scripts - one written in MATLAB and the other using Python and MNE.

## Python/MNE Preprocessing Script

1. To access this script, go to the filepath 'preprocessing_scripts/preprocessing_script.py'.

2. The script first reads a raw brainvision file.

3. Then, it filters the data using a high-pass filter at 1Hz, and a notch filter at 59 to 61 Hz.

4. Then, the data is rereferenced to the TP9 and TP10 channels.

5. ICA is then run on the data and the eye blink component is removed. 

6. The final .set file is exported.