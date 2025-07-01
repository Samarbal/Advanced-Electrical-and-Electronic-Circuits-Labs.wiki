# Lab3: Phasor Representation and Analysis of AC Signals using MATLAB

## Objectives

• Represent sinusoidal AC signals as phasors in MATLAB .

• Perform phasor arithmetic (addition, subtraction) .

• Analyze impedance in RLC circuits using phasors.


##  Introduction — Key Points

⚙️ **1. The Challenge of Time-Domain Analysis**

Analyzing AC circuits in the time domain is often complicated.

This is especially true when dealing with reactive components like:

* Inductors 𝐿 ; which involve derivatives 

* Capacitors 𝐶, which involve integrals 


🔁**2. Why Use Phasor Analysis?**

Phasor analysis transforms these time-domain problems into the frequency domain.

In the frequency domain:

* Differential equations become algebraic equations.

* Solving circuits becomes similar to solving DC circuits (using Ohm’s Law and complex impedances).


📐 **3. What Is a Phasor?**

A phasor is a complex number representation of a sinusoidal signal.

A signal like:

`A · cos(ωt + φ)`

is represented as:

`Ã = A · e^(jφ)  or  A∠φ`

Where:

𝐴: Amplitude (or RMS, depending on context — in this lab we use amplitude)

𝜑: Phase angle (in radians)

𝜔: Angular frequency, implicitly shared across all signals


🧮 **4. Phasors in MATLAB**

MATLAB supports complex numbers natively using j or i:

Both `3 + 4j` and `3 + 4i` are valid.


## Lab Procedure & Exercises

**Q1: Plot the time-domain signal and its phasor representation for a sinusoidal voltage signal defined as:**

                    `𝑣(𝑡) = 10.cos(2𝜋⋅50⋅𝑡 + 45∘)`

**MATLAB code:**

`Vm = 10; % Peak voltage (i's represented as Amplitude in the sinusoidal voltage form )`

`f = 50 ; % Frequency (Hz)`

`phi = pi/4 ; % Phase angle (45 degrees)`

`t = 0:0.0001:0.02 ; % Time vector (start: step: end)`

 `% Time domain signal `

`v_t= Vm*cos(2*pi*f*t + phi); `

 `%Phasor representation `

`V_phasor = Vm*exp(1j*phi);`
 
`% Poltting `

`% poltting time domain signal `

`figure;`

`subplot(2, 1, 1)`

`plot(t, v_t,'LineWidth', 2) ; % (x-axis , y-axis , )`

`title('Time Domain Signal: v(t) = 10 cos(100πt + 45°');`

`xlabel('Time (s)'); ylabel('Voltage (V)');`

`grid on;`
 
`%plotting the phasor (complex palne representation )`

`subplot(2,1, 2);`
 
`compass(V_phasor, 'r');`

`title('Phasor Representation (10∠45°)');`


**output**:
![Phasor Representation](https://github.com/user-attachments/assets/255ac175-4984-4f40-9cd8-4921d34aa5cf)


**Q2: Perform Phasor Addition and Represent the Result in Both Rectangular and Polar Forms**

`𝑉1=8∠20∘`  and   `V2=6∠−30∘`


**MATLAB code:**

`>> % Define Phasors`

`>> V1 = 8*exp(1j*deg2rad(20));   % 8∠20°`

`>> V2 = 6*exp(1i*deg2rad(-30));  % 6∠-30°`

`>> %Phasor Addition `

`>> V_total = V1 + V2 ;`

`>> % After addition on will be in a complex number form then we want to convert it to a polar form `

`>> % Polar / Phasor form `

`>> magnitude = abs(V_total) ;`

`>> phase_deg = rad2deg(angle(V_total));`

`>> disp(['Result Phasor = ', num2str(magnitude), '∠', num2str(phase_deg), '°']);`

`Result Phasor = 12.7164∠-1.1889°`

`>> % plot `

`>> figure;`

`>> compass([V1, V2, V_total]);`

`>> legend('V1 (8∠20°)', 'V2 (6∠-30°)', 'V_{total}');title('Phasor Addition');`

**Output**: 

![Phasor Addition](https://github.com/user-attachments/assets/b41df1b6-6716-4749-90a5-bc2f5aaffe1f)


## Homework:

	1. How does the phasor simplify AC circuit analysis compared to time-domain methods? 

	- Phasors make AC analysis much easier by turning complex differential equations into simple algebra.

	 - We represent the signals as rotating vectors (phasors), instead of sine waves. This way, we can use Ohm’s Law with complex numbers and treat capacitors and inductors just like resistors — but with impedance

	- Calculations on voltages or currents becomes as easy as adding complex numbers.


	2. What happens to impedance in an RLC circuit at resonance? Verify using MATLAB 

	- The inductive and capacitive reactance cancel each other out.

	- So the total impedance = R ; low resistance , max current , no phase difference between the voltage and the current ;

	- Resonant frequency formula: f=1/(2π√LC)

![image](https://github.com/user-attachments/assets/1e0c81dd-64b8-43f8-90f8-c84303b245f6)

      3. If two phasors are 180° apart, what is the magnitude of their resultant? 
	-  They will be in exact opposition direction in the complex plane 
	- And when we sum them they will be subtracted because they are in the same line 


![image](https://github.com/user-attachments/assets/5376f4b3-daf1-42cd-afca-524d30f3841f)


## Further Reading:

https://www.linkedin.com/pulse/phasor-streamlining-ac-analysis-1-yud-buana-ydolc/

https://www.geeksforgeeks.org/physics/phasors/

https://www.electronics-tutorials.ws/accircuits/phasors.html

https://www.electronics-tutorials.ws/accircuits/series-resonance.html
