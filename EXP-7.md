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
<img width="1600" height="1200" alt="7664fea7-8b07-4bf5-9c5d-ba26ba0c921b" src="https://github.com/user-attachments/assets/9cb28eb8-842b-4f4f-befb-2f55104523f6" />
<img width="1600" height="1200" alt="5affcae2-b9f5-43e7-87a5-85cce7f40232" src="https://github.com/user-attachments/assets/f38fc020-5af0-43b4-8868-90de6daff9ee" />
<img width="1600" height="1200" alt="1165dc8b-5acb-4b50-8832-a2f49b8235bd" src="https://github.com/user-attachments/assets/e5bd8422-f7f9-40af-a60a-43bcd766fa16" />

# OUTPUT GRAPH :
<img width="1600" height="1200" alt="ae18e5c0-b484-4fc6-8917-88ef59addf84" src="https://github.com/user-attachments/assets/736fa4da-a5bc-4ffb-a0b7-6e7df7f66eb8" />


# RESULT :
<img width="1600" height="1200" alt="61f91ab4-5130-4f68-976f-5cebefed10bc" src="https://github.com/user-attachments/assets/181e53a1-3b33-4a43-a72e-e343a60e0b53" />

