# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="720" height="1280" alt="31c5237b-cf50-4368-927a-cab5dc6b9b88" src="https://github.com/user-attachments/assets/8ce928b1-5fbb-4d09-8ee6-1c96df27955c" />

<img width="720" height="1280" alt="9dbb35e0-7ff3-4df2-acf9-5e8980b32d0b" src="https://github.com/user-attachments/assets/2616ffdb-69da-4de2-8dfa-dd9d09ec2d1e" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="7c6c719a-2f81-4865-a1db-2997492e4605" src="https://github.com/user-attachments/assets/475c6fae-dd38-402f-8870-e5e6f01f9ee1" />
<img width="720" height="1280" alt="15d01f26-1261-46dd-802b-c6b361bf4a65" src="https://github.com/user-attachments/assets/a8f82687-6390-4204-a6ff-37348161d9aa" />


# RESULT :
<img width="720" height="1280" alt="d150ba98-1601-4ab5-b507-074d00ed9baa" src="https://github.com/user-attachments/assets/a4e84741-58e8-4c60-b940-dbce3cf1635f" />


The FIR filter was designed using Rectangular window.
