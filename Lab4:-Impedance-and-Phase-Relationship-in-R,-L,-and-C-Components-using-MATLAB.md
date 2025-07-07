# Lab4: Impedance and Phase Relationship in R, L, and C Components using MATLAB  


## Objective:

To measure and analyze voltage-current phase relationships and impedance in resistive (R), inductive (L), and capacitive (C) circuits using MATLAB simulations.

## Theory 

1.  **Resistive:** 

- Voltage and current are in phase 

- Calculation : `𝑍𝑅=( 𝑉𝑟𝑚𝑠 / 𝐼𝑟𝑚𝑠) =𝑅` 

2. **Inductive:** 

- Current lags voltage by 90 degrees 

- Calculation :`𝑋𝐿=ωL=2πfL`

             `𝑍𝐿=( 𝑉𝑟𝑚𝑠 / 𝐼𝑟𝑚𝑠 ) ≈j𝑋𝐿`

3. **Capacitive** 

- Current leads voltage by 90 degrees 

- Calculation : `𝑋𝐶=1 / 𝑊𝐶`

            then `𝑍𝐶= ( 𝑉𝑟𝑚𝑠 / 𝐼𝑟𝑚𝑠 ) ≈-j𝑋𝐶`

4. **RLC circuit:**

- Calculation: `Z=R+ j(ωL−(1 / 𝑊𝐶))`.

## Matlab Code

`% Impedance and Phase Relationship in R, L,and C components  

 %Parameters

 R= 100 ; % resistance 100 ohms

 L=0.05 ; % inductance 0.05 henry 

 C= 100e-6 ; % capacitance 100 micro farad

 f = 50 ;   % frequency 50 Hz

 w = 2*pi*f;   % omega / angular frequency 

 V0 = 10  ; % peak voltage

 t = linspace(0, 0.1, 1000) % start - stop - step

% Voltage source (same for all components)

 V = V0 * sin(w*t);
 
%Current calculation 

 I_R = (V0 / R) * sin(w*t) ;    % resistor in phase

 I_L = (V0 / (w*L))* sin (w*t - pi/2); % in inductors the current lages the voltage by 90 degrees (-90)

 I_C = (V0 * w* C ) * sin(w*t + pi/2); % in capacitor the current leads the voltage by 90 degrees (+90) 

% Plotting 

 figure ;

 subplot(3,1,1);

 plot(t, V, 'b', t, I_R, 'r--', 'LineWidth', 1.5);

 title('Resistor: Voltage and Current ');

 legend('Voltage', 'Current');

 xlabel('Time (s)');

 ylabel('Amplitude');

 grid on ;
 
 subplot(3,1, 2);

 plot(t, V, 'b', t, I_L, 'r--', 'LineWidth', 1.5);

 title('Inductor: Voltage and Current');

 legend('Voltage', 'Current');

 xlabel('Time (s)');

 ylabel('Amplitude');

 grid on;
 
 
 subplot(3, 1, 3);

 plot(t, V, 'blue', t, I_C, 'red', 'LineWidth', 1.5);

 title('Capacitor: Voltage and Current');

 legend('Voltage', 'Current');

 xlabel('Time (s)');

 ylabel('Amplitude');

 grid on;`


## Figure 

![Impedance](https://github.com/user-attachments/assets/eb70ed7b-eddd-48fc-b4db-5e53a1ea5146)


