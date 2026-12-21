# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="720" height="1280" alt="86ee4573-c4cb-4450-b796-5cbbd3604751" src="https://github.com/user-attachments/assets/a63ed034-5b8e-4b03-860d-3c3f07a10af9" />
<img width="720" height="1280" alt="91db4807-ef3d-4a94-b34e-f39c1a5eed95" src="https://github.com/user-attachments/assets/a02c70e8-8769-4d65-8e81-d884d2e0b410" />




# OUTPUT GRAPH :
<img width="720" height="1280" alt="91db4807-ef3d-4a94-b34e-f39c1a5eed95" src="https://github.com/user-attachments/assets/9fa1aa51-8f93-4be3-b9fe-6ab05f3aec66" />
<img width="720" height="1280" alt="2417d4f4-9832-4534-87e8-cee9ffdcddbf" src="https://github.com/user-attachments/assets/3c5cc2ac-f444-4ec1-b372-4b5210890a98" />



# Result :
<img width="720" height="1280" alt="21f8ea4d-d6d0-446c-a0d5-e8a338883bcd" src="https://github.com/user-attachments/assets/9bdacfcd-5fea-4c5a-8a25-62a83a829145" />


Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



