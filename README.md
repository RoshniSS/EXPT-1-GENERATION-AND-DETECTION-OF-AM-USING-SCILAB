# EXPT-1-GENERATION-AND-DETECTION-OF-AM-USING-SCILAB
Generation and detection of Amplitude Modulation (AM) using SCILAB. This experiment demonstrates the generation of AM signals by varying the carrier amplitude according to the message signal and the recovery of the original message signal using envelope detection. Includes simulation and waveform analysis.
# AIM: 
To generate and detect the amplitude modulation and demodulation using 
SCILAB and to calculate modulation index of AM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Modulation can be defined as the process by which the characteristics of carrier 
wave are varied in accordance with the modulating wave (signal). Modulation is 
performed in a transmitter by a circuit called a modulator. 
Need for modulation is as follows: 
 Avoid mixing of signals 
 Reduction in antenna height 
 long distance communication 
 Multiplexing 
 Improve the quality of reception 
 Ease of radiation. 
Amplitude Modulation is the process of changing the amplitude of a relatively high 
frequency carrier signal in proportion with the instantaneous value of the modulating 
signal. The output waveform contains all the frequencies that make up the AM signal and 
is used to transport the information through the system. Therefore the shape of the 
modulated wave is called the AM envelope. With no modulating signal the output 
waveform is simply the carrier signal. Coefficient of modulation is a term used to 
describe the amount of amplitude change present in an AM waveform. There are three 
degrees of modulation available based on value of modulation index. 
1) Under modulation : m<1, Em < Ec 
2) Critical modulation: m-1, Em = Ec 
3) Over modulation: m>1, Em > Ec 
Note: Keep all the switch faults in off position 
# Algorithm  
1. Define Parameters 
First, define the parameters for your signals: 
 Carrier frequency (fc) 
 Modulating signal frequency (fm) 
 Sampling frequency (Fs) 
 Duration of the signal (T) 
2.Create a time vector based on the sampling frequency and duration. 
3. Create Modulating Signal 
Define the modulating signal (message signal). 
4. Create Carrier Signal 
Define the carrier signal. 
5. Perform Amplitude Modulation 
Multiply the carrier signal by the modulating signal plus 1 (to ensure the modulation 
depth). 
6. Plot the Signals 
Visualize the modulating, carrier, and modulated signals. 
7. Demodulate the AM Signal 
To demodulate, you can use envelope detection. One way is to rectify the signal and then 
apply a low-pass filter.  
8. Plot the Demodulated Signal 
Visualize the demodulated signal. 
9. Compare Signals 
Compare the original modulating signal with the demodulated signal. 
PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
# CODE
<pre>
clc;
clear;
close;

Em = 15;
Fm = 500;
Ec = 30;
Fc = 5000;
Fs = 50000;

t = 0:1/Fs:3/Fm;

Am = Em .* sin(2 * %pi * Fm * t);
subplot(3,1,1);
plot(t, Am);
title("Message Signal");

C = Ec * sin(2 * %pi * Fc * t);
subplot(3,1,2);
plot(t, C);
title("Carrier Signal");

Eam = (Ec + Am) .* cos(2 * %pi * Fc * t);
subplot(3,1,3);
plot(t, Eam);
title("AM Wave");  
</pre>
# TABULATION
<img width="1576" height="942" alt="image" src="https://github.com/user-attachments/assets/56da5bc5-c783-4cbf-913c-ba52ca67e23f" />

# CALCULATION
<img width="845" height="1290" alt="image" src="https://github.com/user-attachments/assets/1780c8e0-218d-4d0b-be30-37bdb2ae4dd8" />
<img width="872" height="1339" alt="image" src="https://github.com/user-attachments/assets/b808ac55-b28c-401c-b28a-c0ade4f9298a" />

# MODEL GRAPH 
<img width="1356" height="841" alt="image" src="https://github.com/user-attachments/assets/f13eb366-f4b9-4e94-8191-a0d74ba0fdcb" />

# RESULT
<img width="1280" height="624" alt="image" src="https://github.com/user-attachments/assets/960087b8-8fb0-43f0-a4d2-f1866bfb2910" />

<img width="1600" height="587" alt="image" src="https://github.com/user-attachments/assets/aeaecbeb-3a09-4d14-975d-77ed0814de77" />



