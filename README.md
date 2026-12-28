# EXPT-4-GENERATION-AND-DETECTION-OF-FM
Generation and detection of Frequency Modulation (FM) using SCILAB. Demonstrates FM signal generation by varying the carrier frequency according to the message signal and recovering the original message signal using frequency demodulation. Includes simulation and waveform analysis.
# AIM: 
To write a program for Frequency Modulation and Demodulation using SCILAB and to observe 
and measure the frequency deviation and the modulation index of FM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Frequency modulation is a type of modulation in which the frequency of the high frequency 
(carrier) is varied in accordance with the instantaneous value of the modulating signal. 
FREQUENCY DEVIATION f and MODULATION INDEX m f : 
The frequency deviation f represents the maximum shift between the   modulated signal 
frequency, over and under the frequency of the carrier. 
We define modulation index m f  the ratio between f and the modulating frequency 
m=  f / fm 
# FREQUENCY MODULATION GENERATION: 
The circuits used to generate a frequency modulation must vary the frequency of a high 
frequency signal (carrier) as function of the amplitude of a low frequency signal (modulating signal). In 
practice there are two main methods used to generate FM. 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the modulating signal. 
 Beta: Modulation index, which controls the extent of frequency deviation. 
2. Generate Signals: 
 modulating_signal: Sinusoidal signal used for modulation. 
 carrier_signal: The high-frequency carrier signal. 
 modulated_signal: FM modulated signal calculated by varying the carrier frequency according 
to the modulating signal. 
3. FM Modulation: 
 Modulated_signal is obtained by modulating the carrier signal with the modulating signal. 
4. FM Demodulation: 
 Differentiation: Computes the derivative of the modulated signal to extract frequency 
variations. 
 Envelope Detection: Takes the absolute value to retrieve the envelope of the signal. 
 Low-pass Filtering: Applies a Butterworth low-pass filter to smooth the envelope and recover 
the original modulating signal. 
5. Visualization: 
 Plots the modulating signal, carrier signal, FM modulated signal, and demodulated signal for 
analysis. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 

# TABULATION 

<img width="986" height="1600" alt="image" src="https://github.com/user-attachments/assets/53c3c6fb-121c-4649-b00f-d3aa45a34c46" />


# CALCULATION 

<img width="978" height="1600" alt="image" src="https://github.com/user-attachments/assets/d9f94a50-ae1c-4946-b7fa-60ef4247f625" />

<img width="952" height="1306" alt="image" src="https://github.com/user-attachments/assets/f6de58c4-bdce-4e94-bf46-c2bdbeaceff2" />


# MODEL GRAPH 

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/60eb6b7c-dc9e-46bc-838f-5cb848f22227" />


# MARK SPLIT UP

<img width="1599" height="928" alt="image" src="https://github.com/user-attachments/assets/15597bb7-622f-488b-b582-06496ed28ecf" />


# RESULT

<img width="1600" height="631" alt="image" src="https://github.com/user-attachments/assets/7afabe02-20e4-47ff-9cae-dc093ab3c88e" />

