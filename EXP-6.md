# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :
<img width="720" height="1280" alt="6596b9d9-f66a-4dd2-b5ca-3f79650b2a93" src="https://github.com/user-attachments/assets/abfbd018-64ea-4f21-9fb9-aaef2cff768f" />

<img width="720" height="1280" alt="418f539e-932e-43c6-8abb-8f5b7a23bfc2" src="https://github.com/user-attachments/assets/f1fded33-32bd-4d9d-9892-130c02d8ddc9" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="06069147-3bde-4d3c-aa3c-4f4fd055dabb" src="https://github.com/user-attachments/assets/e4c78a8a-25a6-43cb-b8a4-56021ad0452f" />
<img width="720" height="1280" alt="57ee185c-57a6-47d5-a47b-45b2b1f5ad67" src="https://github.com/user-attachments/assets/853399cc-2d3b-4825-9db3-dc5a7d10ce5e" />





# RESULT:
<img width="720" height="1280" alt="d4e17a01-8544-4bfb-bb35-64d0d7eb25e2" src="https://github.com/user-attachments/assets/f639b529-4691-42a4-b562-b9aa2cc32a74" />


A digital Chebyshev low pass filter satisfying the given specifications was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.
