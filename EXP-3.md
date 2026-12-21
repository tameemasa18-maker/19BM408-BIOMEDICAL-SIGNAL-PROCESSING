# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:

<img width="720" height="1280" alt="f9d56181-68c6-40a0-a99b-18dca87de4f5" src="https://github.com/user-attachments/assets/a3b9aebb-cd35-41c0-a94f-a0cac65c1b99" />
<img width="720" height="1280" alt="ce5e1c05-afb1-4473-8163-c843b3787c87" src="https://github.com/user-attachments/assets/b7e782e6-05bd-4ad2-86e8-38a4a3458e4b" />



# OUTPUT GRAPH :
<img width="720" height="1280" alt="8e618116-c0f4-47a1-83e1-b861975c100d" src="https://github.com/user-attachments/assets/d9b37ed2-2468-42a6-b23a-5173dac88007" />

# RESULT:
<img width="720" height="1280" alt="8b9c5840-0d6c-4d4b-82ac-b83d0af2d33c" src="https://github.com/user-attachments/assets/bb132cf6-4e24-4c9e-8f17-7edde3e08ad4" />


Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.


