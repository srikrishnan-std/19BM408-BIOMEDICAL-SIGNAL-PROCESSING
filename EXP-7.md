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
<img width="900" height="1600" alt="eaca9761-c03b-4e25-8607-009eda44fc0d" src="https://github.com/user-attachments/assets/95909f9a-8623-4574-a152-e241d95bb78b" />
<img width="900" height="1600" alt="dba2ee3b-94bf-49cc-9e47-a03e02f9a117" src="https://github.com/user-attachments/assets/c0911913-b91c-4e5a-8696-bed3b922e704" />


# OUTPUT GRAPH :
<img width="900" height="1600" alt="0d4e29af-87ad-4217-837d-cf8134b7d9cd" src="https://github.com/user-attachments/assets/0c08dafb-72ef-452e-a6e6-7cac8178c005" />


# RESULT :
<img width="900" height="1600" alt="dfa2fb82-6a30-483e-8f88-4ec6fd0a8264" src="https://github.com/user-attachments/assets/52cb6aeb-68a5-4ac6-961c-d749cc838bfc" />


