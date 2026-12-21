# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :
<img width="720" height="1280" alt="7e14a7f8-e28f-43d3-a198-171970378392" src="https://github.com/user-attachments/assets/8b0898ac-a62e-454a-8f4c-82eafe7163cc" />



# OUTPUT GRAPH :
<img width="720" height="1280" alt="cab1a44c-4ed3-4be0-bc05-c0d7dd195a90" src="https://github.com/user-attachments/assets/01a6c4aa-f529-4154-b9c1-26ee0b2aa620" />



# RESULT :
<img width="720" height="1280" alt="97f78766-c28e-45ac-bb79-92399c041e2f" src="https://github.com/user-attachments/assets/a6266c80-5723-4dad-88e7-10cbcbccee2b" />


The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

