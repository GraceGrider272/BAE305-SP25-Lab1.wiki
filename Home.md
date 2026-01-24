#  Lab 1 - Well-Equipped: Knowing Your Instruments 
### Lab Members: Katelyn Grider - Logen Dykes 
### Submission: 1/26/26
***

## Introduction:
Electronic measurement instruments are essential tools in engineering for analyzing, testing, and verifying circuit behavior. Accurate measurement of electrical quantities, such as voltage, resistance, capacitance, frequency, and signal amplitude, is critical for understanding and troubleshooting electronic systems. Developing familiarity with common laboratory instruments is, therefore, a foundational skill that supports more advanced experimentation and analysis.  

In this lab, several key pieces of electronic test equipment were introduced, including a digital multimeter, an oscilloscope, a function generator, and a DC power supply. These instruments were used to measure and verify the values of resistors and capacitors, generate electrical signals, and compare results for collaboration and the submission of laboratory reports. Furthermore, we created a repository in GitHub to store the lab reports. This report is stored in this repository as a wiki.
***
 ## Materials:
* 4 Resistors 
* 4 Capacitors 

## Methods and Test
### Assembly Procedures 
All instruments were powered off before any connections were made. The digital multimeter (DMM) was set to the correct measurement mode before use, and lead placement was verified for each measurement. Resistance and capacitance measurements were taken with components disconnected from any power source, while voltage measurements were made with the DMM connected in parallel to the output being measured. 

Resistors were measured individually using the DMM and compared to their expected values based on the color codes and tolerances. The resistance of the test leads was measured and considered when evaluating the results. Capacitors were measured using the DMM's capacitance function, with attention paid to the polarity of electrolytic capacitors to ensure proper measurement.

![image](https://github.com/user-attachments/assets/05aa3350-fe5d-473d-b412-e9b7a9e9f856)
> Set up example of how both resistors and capacitors are measured

The DC power supply output was set and measured using the DMM, and auxiliary outputs were checked against expected values. The function generator was connected to a 10kΩ resistive load, and the oscilloscope was connected in parallel to observe the output waveform. The function generator was set to produce sinusoidal signals at different frequencies and amplitudes. Oscilloscope settings such as cartage scale, time scale, and channel selection were adjusted to clearly display the signal. Signal frequency and amplitude were measured using multiple oscilloscope methods and verified with the DMM.
 
![image](https://github.com/user-attachments/assets/77778355-cd6e-4f18-9883-4b846fd4267c)
>Photo showing the setting used on the Function Generator

![image](https://github.com/user-attachments/assets/9e2b4b89-bc51-443d-b1bc-4699e4fc9cf4)
> Photo showing the set up of measuring the DC Power Supply 

### Test Equipment 
* Fluke 87 V DMM
* Oscilloscope Tektronix TS2012
* Function Generator
* DC Power Supply
### Test Procedures 
* We measured for resistances by placing the DMM on the left and right sides of R1, R2, R3, and R4, respectively, and compared their measured values to the resistances and tolerances indicated by their color code.

Image 1: Measuring Resistor Values

* <img width="220" height="288" alt="Screenshot 2026-01-21 151217" src="https://github.com/user-attachments/assets/94bf4b6d-8b7d-4e28-abaf-b81f976790c9" />




* To measure the capacitance of the capacitor we used the DMM in its farad measuring mode and placed the DMM on the left and right prongs of each capacitor, comparing the measured value to its indicated value.
* To measure the voltage of DC power supply we first powered it on, set it to the desired voltage, plugged in the positive and ground wires, then used the DMM on the positive and ground wires to measure for voltage.

Image 2: Measuring Voltage from the DC Power Supply

<img width="366" height="252" alt="Screenshot 2026-01-21 151245" src="https://github.com/user-attachments/assets/67fe7033-bdf8-4672-9723-ce7f44d0fb6d" />

* To measure the amplitude and frequency of the function generator (FG) we first connected a 10k ohm resistor to the output of the FG and set it to produce a 2kHz sine wave of maximum amplitude. We then observed these values in four different ways. First, we used the “Counting squares” method on the oscilloscope screen. Second, we used the moveable cursors on the oscilloscope. Third, we used the measurement features of the oscilloscope. Lastly, we used the DMM set to measure amperes and then set to measure hertz.

Image 3: Measuring Amperage on the Function Generator through the 10k ohm Resistor

<img width="376" height="272" alt="Screenshot 2026-01-21 151236" src="https://github.com/user-attachments/assets/fc5d4afd-7924-400f-afd9-07d0fe154379" />

## Results 
Our results from measuring resistors, capacitance, voltage output, and function generator output can be seen in the tables below.

Table 1: Series Resistance Values
* <img width="765" height="118" alt="Screenshot 2026-01-21 171132" src="https://github.com/user-attachments/assets/73305615-8357-4a2d-be66-e7c5718d7eea" />


Table 2: Capacitance Values
* <img width="558" height="212" alt="Screenshot 2026-01-21 145552" src="https://github.com/user-attachments/assets/3cc2e56c-20fc-40c3-b5c4-fa41284458ff" />

Table 3: DC Power Supply Voltage Values
* <img width="481" height="185" alt="Screenshot 2026-01-21 145842" src="https://github.com/user-attachments/assets/e9dbae3a-d267-4db7-9197-02d1be4387d5" />

Table 4: Function Generator Values Measured by Each Method
* <img width="480" height="116" alt="Screenshot 2026-01-21 145856" src="https://github.com/user-attachments/assets/4ba8d8b8-4ee9-4807-9a26-3411314b3da7" />

## Discussions

All resistors and capacitors measured during this lab were within their expected tolerance ranges once instrument offsets were taken into account. The digital multimeter (DMM) showed a small inherent value when no component was connected: approximately 0.2 Ω for resistance and 300 pF for capacitance. After subtracting these baseline values from the measured results, all resistor values fell within their specified tolerance limits, and all capacitor values matched their expected values. During capacitor measurements, polarity was only a factor for electrolytic capacitors, as they are polarized components. The ceramic capacitors showed no change in measured value when the polarity was reversed, as expected since they are non-polarized. 

The DC power supply (DCPS) measurements showed strong agreement between the power supply display and the DMM readings. The DCPS display was, on average, about 0.01V lower than the expected value; for example, when set to 1.5V, the DMM measured approximately 1.49V. Similar behavior was observed for the auxiliary voltage outputs. These values match closely because both the DCPS and the DMM are designed to measure steady DC voltages and operate within tight accuracy tolerances. Small differences are expected due to internal calibration limits, display resolution, and measurement uncertainty; the results indicate that both instruments were functioning correctly.  

The function generator, oscilloscope, and DMM showed agreement when appropriate measurement methods were used. The oscilloscope consistently measured the signal frequency at approximately 2 kHz, matching the function generator setting, with the oscilloscope's automatic measurement features providing the most accurate and repeatable results. Amplitude measurements taken with the oscilloscope were within the expected range of approximately 19V, while cursor-based measurements were slightly lower due to manual measurement limitations. 

When the signal amplitude was measured using the DMM, the reading was approximately 7.05V because the DMM measures the root-mean-square (RMS) value of the AC signal rather than the peak or peak-to-peak voltage. For a sinusoidal waveform, the RMS value is equal to the peak voltage divided by the square root of 2. When this relationship is applied, the RMS measurement corresponds to a peak-to-peak voltage of approximately 19.94V, which closely matches the oscilloscope measurements and the expected output of the function generator. This demonstrates that the instruments agree when RMS clauses are properly considered and confirms the correct operation of the measurement equipment.  

## Conclusion  

The most important outcome of this lab was developing a practical understanding of how common electric measurement instruments operate and how their limitations affect measured results. Learning to account for instrument offsets, component tolerances, and measurement uncertainty was critical for accurately verifying resistor, capacitor, voltage, and signal values. The lab demonstrated that small discrepancies between expected and measured values are normal and can be explained by built-in tolerances and measurement methods rather than  equipment malfunction. 

This lab also reinforced the importance of selecting the correct measurement technique for different types of signals. In particular, understanding the difference. between peak, peak-to-peak, and RMS values allowed consistent comparison between the digital multimeter and oscilloscope readings, confirming that the instruments agreed when interpreted correctly. These skills provide a strong foundation for future labs involving more complex circuits, signal analysis, and system verification. 