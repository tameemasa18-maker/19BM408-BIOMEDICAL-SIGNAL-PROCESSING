# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :

<img width="720" height="1280" alt="c45486b9-2e43-4feb-9b2f-3fbdb45e0ddf" src="https://github.com/user-attachments/assets/5f2cdd9d-d5f2-4fdc-9ac9-96ea90917f3a" />
<img width="720" height="1280" alt="e9d5e08c-ca88-4cd5-8a98-9a167cd6406c" src="https://github.com/user-attachments/assets/29dcb609-f450-45f5-a99d-ab0183033330" />


# OUTPUT GRAPH :
<img width="720" height="1280" alt="a350efc6-8cd3-441c-9b13-625d0e7d1c42" src="https://github.com/user-attachments/assets/8194ad73-5dfb-48a0-b5a9-5fb61dd4f706" />



# RESULT :
<img width="720" height="1280" alt="911f635b-7913-4993-956a-91e71cda8080" src="https://github.com/user-attachments/assets/73ef9485-5b7b-43c3-871e-55640548f7b9" />


The FIR filter was designed using Hamming window .

