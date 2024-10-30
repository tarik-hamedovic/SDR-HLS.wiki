# Testing

Various tests were conducted, particularly on external components, to verify their correct functionality. For the internal digital _FPGA_ block, simulations were performed to ensure proper operation.

## LVDS Testing
 To verify the functionality of the _LVDS_ pins, a simple test was implemented. The corresponding Verilog code can be seen [here](https://github.com/TarikHamedovic/SDR-HLS/blob/main/3.Testing/LVDS%20Test/LVDS.v).


In this Verilog code, the signal received at the _lvds_p_ pin, which is declared as an _LVDS_ pin in the [constraint file](https://github.com/TarikHamedovic/SDR-HLS/blob/main/3.Testing/LVDS%20Test/LVDS.lpf), is processed. The _Lattice FPGA_ is configured to output the _LVDS_ signal on every clock edge, as demonstrated in line 16 of the [Verilog code](https://github.com/TarikHamedovic/SDR-HLS/blob/main/3.Testing/LVDS%20Test/LVDS.v).

By applying an external voltage source to the positive and negative _LVDS_ pins, the behavior of the _LVDS_ output can be verified. When a positive differential voltage of +100mV is applied, the _LVDS_ output is confirmed to be high, resulting in 3.3V. Conversely, when a negative differential voltage of -100mV is applied, the output is low, corresponding to 0V.

## Analog to Digital Converter Testing

After successfully testing the _LVDS_ pins, attention shifted to testing the _ADC_. Since the design uses a sigma-delta ADC, it underwent a similar validation. Lattice provides an [AppNote](https://www.latticesemi.com/products/designsoftwareandip/intellectualproperty/referencedesigns/referencedesign03/simplesigmadeltaadc) for implementing a _Sigma-Delta ADC_ design using _LVDS_ pins. The code from this AppNote was utilized in the design, with the only addition being a _PWM_ block. This block uses the digital output of the _Sigma-Delta ADC_ to control the duty cycle. The following results will be shown below.

![ADC1](https://github.com/user-attachments/assets/46fd8f0a-ba54-4273-8c6e-14e2fa9f0d96)

*Figure 1: PWM output when the Analog input is 0V.*

As can be seen on Figure 1, when the analog input is 0V the duty cycle is also close to 0%. It isn't a completely straight line on 0V because of the input noise.

![ADC2](https://github.com/user-attachments/assets/d6549fa2-45d9-4207-a201-5a672370af98)

*Figure 2: PWM output when the Analog input is 1.65V.*

On Figure 2 the analog input is half of 3.3V, which corresponds to 1.65V and the duty cycle is 50\% accordingly.

![ADC3](https://github.com/user-attachments/assets/fe29af25-85d9-42da-a7bd-bc47049975fb)

*Figure 3: PWM output when the Analog input is 3.3V.*

While, as the final test the input analog voltage is the highest at 3.3V which shows the _PWM_ output duty cycle close to 100%. And this test validates the working principle of the _ADC_, where the one bit analog input is oversampled and decimated to give back a _12 bit_signal that feeds the _PWM_ block.


## Speaker Testing

After completing the input testing, the final stage involved evaluating the speaker output. A digital _PWM_ signal generator was implemented in Verilog to test the speakers. Initially, a _PWM_ signal was used to generate a single frequency at a time. Subsequently, a more complex signal, resembling a police siren, was tested, with the frequency increasing and decreasing within the range of human hearing to further assess the speaker's performance.
The code for the police siren can be evaluated [here](https://github.com/TarikHamedovic/SDR-HLS/tree/main/3.Testing/Speaker%20Test).