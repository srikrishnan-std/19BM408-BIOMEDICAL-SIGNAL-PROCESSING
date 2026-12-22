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
<img width="900" height="1600" alt="70d2e2dd-2065-4cb9-bfde-4ef12e2083cc" src="https://github.com/user-attachments/assets/c28ffff4-ace9-4571-9c0b-30d6d3fd279e" />
<img width="900" height="1600" alt="8d4d5665-31b8-455b-a329-8dffea28422c" src="https://github.com/user-attachments/assets/c8e5490a-ec74-4d96-abfc-f16a526149a9" />


# OUTPUT GRAPH :
<img width="900" height="1600" alt="9c5f03f1-c8a6-45b5-9e7d-522765f73fd5" src="https://github.com/user-attachments/assets/a99d9665-0897-41f4-b2db-b5fe9acaf543" />



# RESULT :
<img width="900" height="1600" alt="c8526e8a-d254-4e5f-a613-50c82318994e" src="https://github.com/user-attachments/assets/77fa1936-d24d-4fbb-893d-60af58651bc2" />

