# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="720" height="1280" alt="264c256a-8716-46a8-9b22-c5df87485c41" src="https://github.com/user-attachments/assets/ac6d2c11-779f-4c9b-8fc4-d7c0dec8793b" />
<img width="720" height="1280" alt="6982760f-6100-495e-9d77-8eea3b81ff4c" src="https://github.com/user-attachments/assets/8e11ea27-d03a-4292-bc5d-4a391a180370" />

# OUTPUT GRAPH :

<img width="720" height="1280" alt="76cf813f-a740-48c3-a62a-37c1cc2991ca" src="https://github.com/user-attachments/assets/a3d0cb0d-c8e6-4d41-8f0a-dc0b2f331f4c" />


# RESULT :
<img width="720" height="1280" alt="3c74faec-3696-49b5-b0f9-ba7e3fe26e33" src="https://github.com/user-attachments/assets/d9e3439b-6780-4e7e-a3d7-4cc7341ab90c" />


Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.

