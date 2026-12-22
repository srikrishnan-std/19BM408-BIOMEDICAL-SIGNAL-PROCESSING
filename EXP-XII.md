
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
<img width="900" height="1600" alt="d3f66f67-49b0-4aee-99b3-178a8ad20fec" src="https://github.com/user-attachments/assets/5b0be90c-c6ac-41a0-bffa-75337fa7bede" />
<img width="900" height="1600" alt="9553bae6-5adb-4eb0-985e-590de3f9231d" src="https://github.com/user-attachments/assets/dfd772c2-a4f6-4dbe-bb46-2a9fa0784730" />

# OUTPUT GRAPH :
<img width="900" height="1600" alt="47f202d7-6bdf-41be-838d-11a9aaade3fa" src="https://github.com/user-attachments/assets/eee41703-a2fc-45d9-8afc-39df2c4d06bb" />



# RESULT :
<img width="900" height="1600" alt="6dfa98af-ebf4-4f30-b62c-7c04223fa78e" src="https://github.com/user-attachments/assets/5035fe84-3c56-47c1-b079-dd5d57a692f4" />
