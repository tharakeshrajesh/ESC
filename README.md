# ESC
A probably not working electronic speed controller for a brushless direct current motor. <br>
It is rated for 12V and 20A (probably). <br>
<br>
__IT IS CURRENTLY UNTESTED SO TEST IT AT YOUR OWN WILL.__ <br>
<br>
I recommend reading all the README in each folder. **They are not all the same.**
<br><br>
I will release the code for it soon when I get it to maybe work in the next commit.

## Some other info
This is a custom ESC made from scratch including a MOSFET half-bridge meant for brushless DC motors. Switches phases at high speeds. It takes in 12v and 20a from an XT60 male connector. You can program the STM microcontroller using the SWD header pins located on the board. There are two status LEDs (one on each side) to help with debugging if needed. The LED on the back of the board (D1) is connected to the gate driver fault pins so it will turn on if there is an error with the gate driver. The LED on the front (D3) is connected to the STM32 micocontroller and can be programmed for debugging or something (connected to pin 40). There are NO phase pads or bullet connectors located on the board for this revision so you will need to use alligator clips or something on the MOSFET source pins/body.

# Schematics
<img width="1165" height="824" alt="image" src="https://github.com/user-attachments/assets/9e0490d5-b5ed-43a7-a56c-1e33376db69f" />

# PCB Layout
<img width="580" height="491" alt="image" src="https://github.com/user-attachments/assets/37e4acee-87ec-4fbf-867f-f903bbe58f6c" />
<img width="595" height="494" alt="image" src="https://github.com/user-attachments/assets/bd378bd2-e278-4bfe-bdb5-ded9d47fc1fe" />
<img width="575" height="488" alt="image" src="https://github.com/user-attachments/assets/539793dd-c297-42e1-976a-554873440293" />
<img width="603" height="495" alt="image" src="https://github.com/user-attachments/assets/a3e70daf-ba08-4922-a90c-03d7d18da17b" />

# 3D preview
<img width="1180" height="480" alt="image" src="https://github.com/user-attachments/assets/4a1dd314-83f0-4efb-b3bb-3591dfdce5b2" />

# BOM
| Item                 | Quantity | LCSC Part # |
|----------------------|----------|-------------|
| 470µF capacitors     | 2        | C403803     |
| 22uF capacitor       | 1        | C602037     |
| 100nF capacitors     | 6        | C466234     |
| 10nF capacitor       | 1        | C100042     |
| 1µF capacitor        | 1        | C29266      |
| 220µF capacitor      | 1        | C5357184    |
| 47nF capacitor       | 1        | C285062     |
| 1µF 6.3V capacitor   | 1        | C107372     |
| 1µF 25V capacitor    | 1        | C52923      |
| 100nF 6.3V capacitor | 1        | C2176584    |
| 100nF 25V capacitor  | 1        | C100072     |
| LED                  | 2        | C19171390   |
| Schottky diode       | 1        | C260396     |
| SWD Headers 1x2      | 2        |             |
| XT60 connector       | 1        | C98732      |
| 68µH inductor        | 1        | C2041353    |
| MOSFETs              | 6        | C152614     |
| 1.8kΩ resistors      | 1        | C185354     |
| 4.7Ω resistors       | 6        | C2906942    |
| 10kΩ resistors       | 5        | C98220      |
| 3.3kΩ resistors      | 3        | C2907023    |
| 0Ω resistors         | 3        | C17477      |
| 1kΩ resistor         | 1        | C2907002    |
| 100Ω resistors       | 2        | C2906981    |
| Tactile buttons      | 2        | C2886900    |
| Buck converter       | 1        | C92134      |
| Gate driver          | 1        | C2150452    |
| STM32 MCU            | 1        | C529355     |

Costs vary depending on region and availability.

# Contact
email -> trajesh@3272010.xyz