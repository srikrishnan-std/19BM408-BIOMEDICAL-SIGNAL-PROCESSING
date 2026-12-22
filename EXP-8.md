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
<img width="900" height="1600" alt="eaca9761-c03b-4e25-8607-009eda44fc0d" src="https://github.com/user-attachments/assets/a7be19e5-7431-4c26-a05c-16a7f4a59094" />
<img width="900" height="1600" alt="dba2ee3b-94bf-49cc-9e47-a03e02f9a117" src="https://github.com/user-attachments/assets/c3644368-7b54-49ac-899d-af513d6ba2c8" />

# OUTPUT GRAPH :
<img width="900" height="1600" alt="0d4e29af-87ad-4217-837d-cf8134b7d9cd" src="https://github.com/user-attachments/assets/6c5809f4-4b85-4501-9d26-82aee5b33c4a" />


# RESULT :
<img width="900" height="1600" alt="dfa2fb82-6a30-483e-8f88-4ec6fd0a8264" src="https://github.com/user-attachments/assets/2b9c504f-3756-4fda-9c61-e4325883176e" />
