# simulation-of-self-discharge-at-different-temperatures-using-COMSOL-Multiphysics

I simulated one year of self-discharge of a lead-acid cell in COMSOL Multiphysics at -10, 0, 25 and 50 °C, including HER and OER side reactions.
1. Modelled temperature-dependent electrolyte diffusion and conductivity
2. Added Arrhenius dependence to the side-reaction exchange current densities
3. Tracked SOC, voltage and acid concentration over 365 days

Soc loss rises with temperature: about 1.79% at -10oC, 3.572% at 0oC, 12.83% at 25oC and 25.737% at 50oC.
Voltage loss also rises with temperature: about 2.6 mV at -10oC, 6 mV at 0oC, 23.9 mV at 25oC and 57.5 mV at 50oC.
Below 0oC the loss is small, because-se the side reaction kinetics slow down.
Temperature dependence enters through the Arrhenius from of the HER/OER i0, plus D(c,T) and σ(c,T).

## Results 
# figure 1: state of charge vs time 
<img width="847" height="594" alt="image" src="https://github.com/user-attachments/assets/db419f00-2be4-45f1-a6e4-348e488f80f5" />

# figure 2: voltage vs time 
<img width="847" height="595" alt="image" src="https://github.com/user-attachments/assets/250d2d4e-c003-49d4-a619-095dbd6b311c" />
