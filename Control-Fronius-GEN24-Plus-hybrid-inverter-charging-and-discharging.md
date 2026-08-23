Arska [1.3 version](https://github.com/Netgalleria/arska-node/tree/dev-1.3) supports controlling charging and discharging of batteries connected to Fronius GEN24 Plus hybrid inverters

<img width="840" alt="image" src="https://github.com/user-attachments/assets/9b679802-dfe9-4ade-9c43-a92f5a415b36" />

### Channel type Fronius GEN24 Plus charging 
To control your inverter from Arska, define a channel of type "Fronius GEN24 Plus charging (int)" with IP address of your inverter. Enable Modbus ( int&SF mode) TCP in your inverter.
### Using (dis)charging profiles in a rule set
In the baseline Arska version you define target states (up/down) for rules and additional default state which is applied if none of the rule conditions is matching, [see more](https://github.com/Netgalleria/arska-node/wiki/Channels). For inverter channels you define target control profiles which are applied respectively .
In the ruleset of inverter channels control profiles are used:
| profile | note         | 
|---|---|
| Charge 100%/75%/50%/25%  | Charge at respective power 
| Charge 0%  | Charging and discharging is blocked
| Discharge 100%/75%/50%/25%  | Discharge at respective power 
| No control |  Charging is controlled by the inverter, not by Arska

<img width="612" alt="image" src="https://github.com/user-attachments/assets/1cc4d3f4-02b5-4de9-90f0-e2f46494fe83" />


### Testing and manually controlling control profiles
At the dashboard you can manually schedule charging profiles.
<img width="612" alt="image" src="https://github.com/user-attachments/assets/aea5d3c1-862a-4949-b87c-779948ae1c74" />

### Battery charging level SoC
State of Charging (SoC) is queried from the inverter once per 5 minutes. SoC percentage is updated to variable 600 which can be used channel rules. 
![image](https://github.com/user-attachments/assets/2ce20132-aaaf-4c25-8e9f-b3a77544abf1)

In addition SoC level is visible in the dashboard graphics.
<img width="574" alt="image" src="https://github.com/user-attachments/assets/c41e1d2d-f62e-4ce1-8589-0dd4e29c8796" />

## Inverter settings
Copied from https://github.com/Netgalleria/arska-node/discussions/59
<img width="1403" height="729" alt="image" src="https://github.com/user-attachments/assets/50a4009e-51fb-4c71-bf74-382dbcabf8e7" />
<img width="1874" height="411" alt="image" src="https://github.com/user-attachments/assets/7d4c17dc-4929-4463-b1ea-c8019f9fa2ac" />



