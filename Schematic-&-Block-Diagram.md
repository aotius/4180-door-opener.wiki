## Block Diagram

![](https://i.imgur.com/mKcx9ZK.png)

## Wiring Schematic

![](https://i.imgur.com/MgFEKUB.png)

## Wiring Details

### Bluetooth Module

|5V Jack|mbed|Bluetooth Module|
|-------|----|----------------|
||gnd|gnd|
|5V+||Vin|
||nc|RTS|
||p14|TXO|
||p13|RXI|
||gnd|CTS|		

### Audio Amp & Speaker

|mbed|Audio Amp|Speaker|		
|----|---------|-------|
|p25|in+||
||S(low for shutdown)||
||out+|+|
||out-|-|
|gnd|in-||
|Vout (3.3V)|PWR+||
|gnd|PWR-||			

### Push Button
		
|mbed|Pushbutton|
|----|----------|
|p8|Top right lead|	
|gnd|Bottom right lead|		

### Motor Driver

|5V Jack|mbed|Motor Driver|DC Motor|Servo Motor|
|-------|----|------------|--------|-----------|
||gnd|gnd|||	
|||A02|+||	
|||A01|-||
||Vout (3.3V)|Vcc|||
|5V+||VM||
||Vout (3.3V)|STBY||
||p12|A11||		
||p11|A12||		
||p22|PWMA||
|5V+||||red|
||gnd|||black|
||p23|||yellow|

### WiFi Module

|5V Jack|mbed|WiFi Module|
|-------|----|-----------|
||gnd|gnd|	
|5V+||V+|		
||p26|RST|		
||p28|RX|		
||p27|TX|		