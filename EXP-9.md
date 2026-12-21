# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="967" height="1280" alt="f9abedde-bd04-4ba2-9961-61d626344870" src="https://github.com/user-attachments/assets/8ccf37a4-c52a-44aa-92ce-e0c239f4c689" />
<img width="720" height="1280" alt="e7ddd804-2bbe-4cc5-86de-e6efa79c9a05" src="https://github.com/user-attachments/assets/e3e735a7-9d14-4f18-a1ce-f3ce0ac6c943" />


# OUTPUT GRAPH :
<img width="720" height="1280" alt="054c6226-6373-419c-808c-b8e52d6bd63f" src="https://github.com/user-attachments/assets/67b700e1-c8f5-450a-9392-4cf665af3172" />



# RESULT :
<img width="720" height="1280" alt="9fc04e9c-9b27-422f-89ac-272af063e245" src="https://github.com/user-attachments/assets/f7fa390e-1e6b-44dd-ade3-880b4471d5cb" />

The FIR filter was designed using Hanning window.
