# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="720" height="1280" alt="2fb4cc4a-3797-4d6e-af6d-51b40bd7a63c" src="https://github.com/user-attachments/assets/5c127d1c-7095-4db3-adc5-74e0d8ed854d" />
<img width="720" height="1280" alt="2e7d2322-e776-4e20-b5aa-0699fbcdaa8c" src="https://github.com/user-attachments/assets/95867d13-81bc-4e40-9974-59c27968b889" />




# OUTPUT GRAPH :
<img width="720" height="1280" alt="cddd6392-4ee4-4d0b-ade9-e028fef2869c" src="https://github.com/user-attachments/assets/18f5ead2-f216-4a25-8ccd-89152429a5af" />
<img width="720" height="1280" alt="6a9ec300-db10-4c7d-bfe6-f105130ff53d" src="https://github.com/user-attachments/assets/18f51f2b-03ac-4da1-ac11-397b1be81f62" />


# RESULT :
<img width="720" height="1280" alt="3f7a024b-15f5-408d-82ee-5eb3e7a73544" src="https://github.com/user-attachments/assets/3915ea32-0a99-4853-b0fc-4c8f069fa869" />


The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

